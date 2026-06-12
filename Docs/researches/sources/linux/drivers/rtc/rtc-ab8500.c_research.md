# Research: sources/linux/drivers/rtc/rtc-ab8500.c

## Purpose
`rtc-ab8500.c` is the RTC driver for the ST-Ericsson AB8500 PMIC. It exposes a minute/seconds counter clock, minute-resolution alarm, a calibration sysfs attribute, alarm wake IRQ support, and a shifted start time beginning at year 2000.

## Important APIs And Data Structures
- Time register arrays `ab8500_rtc_time_regs[]` and `ab8500_rtc_alarm_regs[]` define the PMIC register order.
- `COUNTS_PER_SEC` converts fractional second counter ticks into seconds.
- `ab8500_rtc_ops` implements read/set time, read/set alarm, and alarm IRQ enable.
- Sysfs attribute `rtc_calibration` maps signed calibration values to the PMIC sign/magnitude register.

## Control Flow
Read time requests a latched RTC read, polls until the request bit clears, reads five watch registers, converts 24-bit minutes plus fractional seconds into seconds, and returns `rtc_time`. Set time converts requested seconds into minutes plus RTC-resolution seconds, writes the watch registers, and issues a write request.

Alarm reads inspect `RTC_ALARM_ENA`, read 24-bit alarm minutes, and return a minute-resolution time. Alarm writes store minute count and calls `ab8500_rtc_irq_enable()`. Probe obtains the named `"ALARM"` IRQ, verifies RTC supply status, enables wake capability and wake IRQ, allocates the RTC, marks `RTC_FEATURE_ALARM_RES_MINUTE`, clears update interrupts, sets range and start offset, adds the calibration sysfs group, and registers the RTC.

## Dependencies
- ABx500 MFD register accessors and AB8500 register bank definitions.
- RTC core, platform driver, PM wake IRQ helper, OF, delay, and sysfs attribute APIs.
- Uses `rtc_add_group()` to attach driver-specific attributes to the RTC device.

## Integration Points
- Platform id `"ab8500-rtc"` supplies the `rtc_class_ops`.
- The core's start-time handling uses `rtc->start_secs = RTC_TIMESTAMP_BEGIN_2000` and `set_start_time = true`.
- Alarm IRQ handler reports `RTC_IRQF | RTC_AF` and relies on the core for userspace notification.

## Risks
- Alarm resolution is only one minute; callers relying on seconds precision must be handled by core rounding behavior.
- Time read polling has a one-second timeout; slow or wedged hardware returns partial failure.
- Calibration input is in half-ppm units and excludes `-128`; incorrect conversion would write the PMIC's sign/magnitude format wrongly.
- The shifted range and 24-bit minute maximum must remain consistent with core offset logic.

## Test/Build Signals
- Build requires ABx500/AB8500 MFD support and RTC core.
- Runtime signals include `"RTC supply failure"`, calibration sysfs errors, and alarm IRQ debug output.
- Tests should cover read-request polling, set/read around year-2000 start, minute-resolution alarms, wake IRQ setup, and calibration read/write limits.
