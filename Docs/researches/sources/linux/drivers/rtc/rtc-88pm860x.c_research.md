# Research: sources/linux/drivers/rtc/rtc-88pm860x.c

## Purpose
`rtc-88pm860x.c` drives the RTC block inside Marvell 88PM860x PMICs. It manages a counter-plus-base wall clock, one alarm, PMIC wake state, and an internal VRTC voltage calibration work item.

## Important APIs And Data Structures
- `struct pm860x_rtc_info` holds the PMIC chip, selected I2C client, RTC device, delayed calibration work, IRQ, and VRTC target.
- Page registers `REG*_ADDR`/`REG*_DATA` store the writable time base; `PM8607_RTC_COUNTER1` supplies the read-only counter.
- `PM8607_RTC_EXPIRE1` stores alarm delta seconds, while `PM8607_RTC1` carries `ALARM_EN`, `ALARM_WAKEUP`, `ALARM`, and `RTC1_USE_XO`.
- `pm860x_rtc_ops` implements time, alarm, and alarm IRQ enable callbacks.

## Control Flow
Probe selects the correct PMIC I2C endpoint, sets page-address registers for the 32-bit base, requests the alarm IRQ, registers the RTC, switches the RTC to the crystal oscillator, and starts VRTC calibration when compiled in. Time reads bulk-read the base bytes and counter bytes, add them, and convert to `rtc_time`; time writes compute a new base from requested seconds minus current counter and write it into page data registers.

Alarm reads combine base plus `EXPIRE1` and derive enable/pending bits. Alarm writes disable alarm IRQ, compute delta seconds from absolute alarm time minus base, write `EXPIRE1`, and update alarm/wakeup/status bits. The threaded IRQ clears alarm enable while preserving wake/status bits and calls `rtc_update_irq()`. Calibration periodically samples VRTC, nudges `PM8607_RTC_MISC1`, reschedules if adjusted, and disables measurement when stable.

## Dependencies
- Marvell 88PM860x MFD functions such as `pm860x_bulk_read()`, `pm860x_page_bulk_read()`, `pm860x_set_bits()`, and companion-client selection.
- RTC core conversion and registration APIs.
- Device tree parsing for `marvell,88pm860x-vrtc`.
- Workqueue and sleep APIs for VRTC calibration.

## Integration Points
- Registered as the `88pm860x-rtc` platform child of the PMIC MFD.
- Uses `chip->wakeup_flag` during suspend/resume when the RTC may wake the system.
- Optional DT child node `rtc` provides VRTC target configuration.
- Exposes standard RTC time/alarm operations with `range_max = U32_MAX`.

## Risks
- Several low-level PMIC reads/writes are not checked, so communication failures can be hidden.
- Alarm delta calculation assumes requested alarm seconds are not before the stored base; core validation normally prevents past framework alarms but direct driver use would be fragile.
- VRTC calibration is always compiled by the local define and can touch measurement registers long after probe unless remove cancels it.
- Counter/base representation is limited to 32-bit seconds.

## Test/Build Signals
- Build requires the 88PM860x MFD and I2C helper APIs.
- Runtime signals include failed IRQ request logs, VRTC debug messages, and wake flag changes during suspend/resume.
- Tests should cover base page programming, alarm IRQ handling, DT VRTC values, calibration disable on remove, and wake-capable suspend.
