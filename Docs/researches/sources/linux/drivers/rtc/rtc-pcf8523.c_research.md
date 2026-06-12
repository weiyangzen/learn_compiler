# Research: sources/linux/drivers/rtc/rtc-pcf8523.c

## Purpose
This file implements an I2C RTC driver for NXP PCF8523 and Micro Crystal RV8523-compatible chips. It covers BCD timekeeping, minute-resolution alarms, oscillator and battery-low voltage reporting, offset calibration, backup switch mode parameters, quartz load capacitance setup, and wake-capable IRQ handling.

## Important APIs/data structures
`struct pcf8523` holds the `rtc_device` and regmap. `pcf8523_rtc_ops` supplies time, alarm, ioctl, offset, and RTC parameter operations. Register definitions cover control, time, alarm, offset, and timer/clockout control registers. `pcf8523_param_get()` and `pcf8523_param_set()` expose `RTC_PARAM_BACKUP_SWITCH_MODE`.

## Control flow
Probe verifies I2C functionality, initializes regmap, allocates the RTC, applies capacitance from `quartz-load-femtofarads`, checks the oscillator-stop flag, and clears standby backup mode if needed after OS detection. It sets range and feature bits, optionally configures the timer/clockout control and threaded IRQ, enables wake handling when IRQ or `wakeup-source` is present, then registers the RTC. Reads bulk-read control and time registers, rejecting STOP or oscillator-stop states. Sets stop the clock, write time registers, and restart even if the bulk write fails. Alarm writes disable AIE, clear control2, write minute/hour/day with weekday disabled, then re-enable when requested.

## Dependencies
The file depends on I2C, regmap, RTC, BCD, bitfield helpers, OF properties, and PM wake IRQ helpers. It uses firmware properties for quartz load and wakeup source. It relies on regmap bulk operations for coherent time/alarm accesses.

## Integration points
The I2C table binds `pcf8523`; OF matches `nxp,pcf8523` and `microcrystal,rv8523`. The RTC core receives alarm, offset, voltage-loss ioctl, and backup-switch parameter support. Suspend/resume use IRQ wake when the device may wake the system.

## Risks
The OS and STOP bits make time invalid, so callers must handle `-EINVAL` until a valid time is set. Alarm resolution is minute-only and seconds are forced to zero. `pcf8523_rtc_set_alarm()` clears all of control2, so changes to shared bits would need careful review. Backup switch mode encodings are non-linear and must stay aligned with hardware definitions. Offset conversion selects between 4340 and 4069 ppb steps and can clamp silently to hardware range.

## Test/build signals
Build signals include I2C/regmap/RTC support and PM sleep coverage. Runtime signals include successful RTC registration, valid `RTC_VL_READ` flags for battery-low and invalid data, offset read/write behavior, backup switch mode parameter round trips, wake IRQ setup, and alarm event delivery through `rtc_update_irq()`.
