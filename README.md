# AstraReboot-Script

#!/usr/bin/env bash
set -Eeuo pipefail

# Сколько ждать корректной остановки служб и процессов 1С
WAIT_STOP_SEC="${WAIT_STOP_SEC:-300}"

# Перезагружать ОС после успешной остановки: 1 = да, 0 = нет
DO_REBOOT="${DO_REBOOT:-1}"

# Если службы 1С не найдены, перезагружать сервер: 1 = да, 0 = нет
REBOOT_IF_NO_1C_UNITS="${REBOOT_IF_NO_1C_UNITS:-0}"

# Дополнительная регулярка для ваших нестандартных имён служб, если нужно
# Пример запуска:
# EXTRA_UNIT_REGEX='my-1c-prod|my-1c-test' /usr/local/sbin/1c-graceful-reboot.sh
EXTRA_UNIT_REGEX="${EXTRA_UNIT_REGEX:-}"

LOG_FILE="${LOG_FILE:-/var/log/1c-graceful-reboot.log}"

if [[ "${EUID}" -ne 0 ]]; then
    echo "Ошибка: скрипт нужно запускать от root или через sudo." >&2
    exit 1
fi

touch "$LOG_FILE"

log() {
    echo "$(date '+%F %T') $*" | tee -a "$LOG_FILE"
}

die() {
    log "ОШИБКА: $*"
    exit 1
}

command -v systemctl >/dev/null 2>&1 || die "systemctl не найден. Скрипт рассчитан на systemd."

is_1c_unit() {
    local unit="$1"
    local meta
    meta="$(systemctl show "$unit" \
        -p Id \
        -p Description \
        -p ExecStart \
        -p FragmentPath \
        -p DropInPaths \
        --no-pager 2>/dev/null || true)"

    # Ищем типовые службы/описания/пути 1С:
    # srv1cv83, srv1cv8*, 1C:Enterprise, 1С:Предприятие, /opt/1cv8, /opt/1C/v8, ragent.
    local regex='srv1cv8|srv1c|1[cс].*(enterprise|предприят|server|сервер)|/opt/(1[cс]v8|1[cс]/v8)|(^|[=/[:space:]])ragent([;[:space:]]|$)'

    if printf '%s\n' "$unit" "$meta" | grep -Eiq "$regex"; then
        return 0
    fi

    if [[ -n "$EXTRA_UNIT_REGEX" ]] && printf '%s\n' "$unit" "$meta" | grep -Eiq "$EXTRA_UNIT_REGEX"; then
        return 0
    fi

    return 1
}

find_running_1c_units() {
    local unit

    while read -r unit; do
        [[ -z "$unit" ]] && continue

        if is_1c_unit "$unit"; then
            printf '%s\n' "$unit"
        fi
    done < <(
        systemctl list-units \
            --type=service \
            --state=running \
            --no-legend \
            --no-pager \
            --plain | awk '{print $1}'
    )
}

one_c_processes() {
    # Проверяем именно серверные процессы 1С.
    pgrep -fa '(^|/)(ragent|rmngr|rphost)([[:space:]]|$)' || true
}

wait_unit_inactive() {
    local unit="$1"
    local deadline=$((SECONDS + WAIT_STOP_SEC))
    local state

    while (( SECONDS < deadline )); do
        state="$(systemctl is-active "$unit" 2>/dev/null || true)"

        case "$state" in
            inactive|failed|unknown)
                return 0
                ;;
        esac

        sleep 2
    done

    return 1
}

wait_1c_processes_gone() {
    local deadline=$((SECONDS + WAIT_STOP_SEC))

    while (( SECONDS < deadline )); do
        if [[ -z "$(one_c_processes)" ]]; then
            return 0
        fi

        sleep 2
    done

    return 1
}

log "Поиск запущенных служб сервера 1С..."

mapfile -t units < <(find_running_1c_units | sort -u)

if (( ${#units[@]} == 0 )); then
    log "Запущенные systemd-службы 1С не найдены."

    if [[ -n "$(one_c_processes)" ]]; then
        log "Но найдены серверные процессы 1С:"
        one_c_processes | tee -a "$LOG_FILE"
        die "Процессы 1С есть, но systemd-службы не найдены. Возможно, 1С запущена вручную или имя службы нестандартное. Перезагрузка отменена."
    fi

    if [[ "$REBOOT_IF_NO_1C_UNITS" != "1" ]]; then
        log "Перезагрузка отменена, потому что службы 1С не найдены. Для принудительной перезагрузки задайте REBOOT_IF_NO_1C_UNITS=1."
        exit 0
    fi
else
    log "Найдены службы 1С:"
    printf ' - %s\n' "${units[@]}" | tee -a "$LOG_FILE"

    stop_failed=0

    for unit in "${units[@]}"; do
        log "Остановка службы: $unit"

        if systemctl stop "$unit"; then
            log "Команда остановки отправлена: $unit"
        else
            log "Не удалось остановить службу: $unit"
            stop_failed=1
        fi
    done

    if [[ "$stop_failed" -ne 0 ]]; then
        die "Одна или несколько служб 1С не остановились через systemctl. Перезагрузка отменена."
    fi

    for unit in "${units[@]}"; do
        log "Ожидание завершения службы: $unit"

        if wait_unit_inactive "$unit"; then
            log "Служба остановлена: $unit"
        else
            systemctl status "$unit" --no-pager | tee -a "$LOG_FILE" || true
            die "Служба не перешла в inactive/failed за ${WAIT_STOP_SEC} секунд: $unit. Перезагрузка отменена."
        fi
    done

    log "Проверка оставшихся процессов ragent/rmngr/rphost..."

    if wait_1c_processes_gone; then
        log "Серверные процессы 1С завершены."
    else
        log "Остались процессы 1С:"
        one_c_processes | tee -a "$LOG_FILE"
        die "Процессы 1С не завершились за ${WAIT_STOP_SEC} секунд. Перезагрузка отменена."
    fi
fi

if [[ "$DO_REBOOT" == "1" ]]; then
    log "Все проверки пройдены. Перезагрузка сервера..."
    systemctl reboot
else
    log "DO_REBOOT=0, перезагрузка не выполняется."
fi