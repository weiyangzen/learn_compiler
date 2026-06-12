# Research: sources/linux/drivers/platform/cznic/turris-omnia-mcu-sys-off-wakeup.c

## Purpose
This feature driver registers Turris Omnia MCU restart, poweroff, and wakeup support. It also exposes the MCU wakeup timer as an RTC alarm-only device so standard tools like `rtcwake` can schedule wake from powered-off state.

## Important APIs/Data Structures
The RTC operations are `omnia_read_time`, `omnia_read_alarm`, `omnia_set_alarm`, and `omnia_alarm_irq_enable`. System-off callbacks are `omnia_power_off` and `omnia_restart`. `struct omnia_mcu` stores `rtcdev`, `rtc_alarm`, and `front_button_poweron`.

## Control Flow
Registration always installs a firmware-priority restart handler. If `OMNIA_FEAT_POWEROFF_WAKEUP` is absent, it stops there. If present, it installs a poweroff handler, allocates and registers an RTC device with `RTC_FEATURE_ALARM_WAKEUP_ONLY`, sets the range to `U32_MAX`, and defaults front-button power-on to true.

The RTC time is MCU uptime from `OMNIA_CMD_GET_UPTIME_AND_WAKEUP`, not wall-clock time. Alarm enable writes an MCU wakeup time or zero. Poweroff builds `OMNIA_CMD_POWER_OFF` with magic, optional front-button power-on flag, and a big-endian CRC32 over the little-endian command fields. Restart writes light or hard reset bits through `OMNIA_CMD_GENERAL_CONTROL` based on `reboot_mode`.

## Dependencies
The file depends on I2C MCU command helpers, RTC class, sys-off handler registration, CRC32, reboot mode state, sysfs, and unaligned endian helpers.

## Integration Points
The base MCU driver calls `omnia_mcu_register_sys_off_and_wakeup` early in probe. The optional sysfs attribute group exposes `front_button_poweron` only when the firmware feature is present.

## Risks
The RTC is not a real-time clock; it reports MCU uptime, so user expectations must match the alarm-only semantics. Poweroff CRC construction is a firmware-specific endian contract. The sysfs `front_button_poweron` flag affects the next poweroff command but is not written to the MCU immediately. Restart returns `NOTIFY_DONE` even if command send fails after logging.

## Test/Build Signals
Build with `CONFIG_TURRIS_OMNIA_MCU_SYSOFF_WAKEUP`. Test restart on all firmware, poweroff feature gating, RTC time/alarm readback, alarm enable/disable writes, front-button poweron sysfs visibility and parsing, CRC command format, hard versus light reboot mode, and command failure logging.
