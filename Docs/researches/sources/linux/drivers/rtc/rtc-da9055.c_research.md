# Research: sources/linux/drivers/rtc/rtc-da9055.c

## Purpose
`rtc-da9055.c` implements the RTC class driver for Dialog DA9055 PMICs. It enables the PMIC RTC/crystal, reads/writes calendar registers, manages alarm state, and handles suspend/resume alarm policy.

## Important APIs/Data Structures
`struct da9055_rtc` stores the RTC device, parent `struct da9055`, and cached `alarm_enable` state. The main helpers are `da9055_rtc_device_init()`, `da9055_rtc_enable_alarm()`, `da9055_read_alarm()`, `da9055_set_alarm()`, and `da9055_rtc_get_alarm_status()`. `da9055_rtc_ops` exposes the RTC callbacks.

## Control Flow
Probe gets parent PMIC data, initializes RTC enable/crystal/power-down/reset-mode bits, disables tick alarm wake, reads current alarm enable state, initializes wakeup, registers the RTC, then requests named IRQ `ALM`. Time reads first check the `DA9055_RTC_READ` readiness bit before group-reading six counter registers. Time writes group-write seconds through year. Alarm setting disables the alarm, writes minute/hour/day/month/year, and re-enables it. The threaded alarm IRQ disables the alarm and reports `RTC_AF`.

## Dependencies
The file depends on DA9055 MFD register APIs and platform data, platform-device binding, RTC framework, threaded IRQs, and PM operations.

## Integration Points
It binds platform device `da9055-rtc`. PM suspend disables alarms when the RTC is not a wake source; resume/thaw/restore re-enables only if the cached `alarm_enable` was set. Poweroff uses the same suspend policy.

## Risks
Unlike DA9052, this driver does not explicitly validate year range in set-time/set-alarm, so invalid `tm_year` values can wrap into PMIC fields. Read-time returns `-EBUSY` if the PMIC readiness bit is not set. Alarm IRQ registration failures are logged but returned through the common `ret` path. PM state depends on cached `alarm_enable` staying synchronized with hardware writes.

## Test/Build Signals
Build requires DA9055 MFD headers, IRQ, RTC, and PM support. Runtime tests should cover RTC/crystal enablement, readiness-bit handling, time round trips, alarm IRQ oneshot behavior, named IRQ lookup, and suspend/resume behavior with wakeup enabled and disabled.
