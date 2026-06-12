# Research: sources/linux/drivers/rtc/rtc-rc5t583.c

## Purpose
This platform driver supports the RTC inside the Ricoh RC5T583 PMIC. It provides BCD timekeeping, year-alarm support, alarm IRQ reporting, wakeup support, and suspend/resume restoration of interrupt enables.

## Important APIs/data structures
`struct rc5t583_rtc` stores the RTC device and a saved interrupt-enable register value. The parent `struct rc5t583` is retrieved from the parent device and supplies the regmap. `rc5t583_rtc_ops` provides time, alarm, and alarm IRQ enable hooks. Macros define register counts and Y-alarm control/status bits.

## Control flow
Probe allocates private state, clears pending RTC interrupts, clears the adjust register, derives the Y-alarm IRQ from platform IRQ base, requests a threaded IRQ, enables device wakeup, and registers the RTC. Time read/write bulk-transfer seven BCD registers. Alarm read/write bulk-transfer the year-alarm register set, with seconds forced to zero. Alarm programming disables Y-alarm, writes alarm fields, and re-enables if requested. The IRQ handler reads CTL2, detects Y-alarm status, clears it, writes CTL2 back, and calls `rtc_update_irq()`.

## Dependencies
The driver depends on the RC5T583 MFD parent, parent regmap, platform IRQ base data, RTC core, interrupts, BCD helpers, and PM sleep callbacks.

## Integration points
The platform driver name and alias are `rtc-rc5t583`. It integrates with the parent MFD through `dev_get_drvdata(dev->parent)` and `rc5t583_platform_data`. Suspend/resume save and restore `RC5T583_RTC_CTL1`.

## Risks
Probe requires a positive `irq_base`; without it, wake/alarm use is unavailable and probe returns the current `ret` value. The IRQ handler reports handled even when no RTC event bits were set after a successful CTL2 write. Alarm seconds are not supported. Parent platform data is assumed present and valid.

## Test/build signals
Build coverage requires the RC5T583 MFD definitions, platform bus, RTC, and PM sleep support. Runtime signals include CTL2/ADJ initialization, derived IRQ request success, BCD time read/write, Y-alarm enable/status behavior, wakeup capability, and interrupt enable restoration after suspend/resume.
