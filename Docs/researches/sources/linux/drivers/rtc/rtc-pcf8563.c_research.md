# Research: sources/linux/drivers/rtc/rtc-pcf8563.c

## Purpose
This file implements the I2C driver for Philips/NXP PCF8563 and compatible Epson/Micro Crystal/NXP RTCs. It provides BCD timekeeping, minute-resolution alarms, voltage-low reporting, optional clock output registration, and wake-capable alarm IRQ handling.

## Important APIs/data structures
`struct pcf8563` holds the RTC device, century polarity heuristic state, regmap, and optional common-clock hardware. `pcf8563_rtc_ops` supplies ioctl, time, alarm, and alarm IRQ enable hooks. Clock-output support is implemented through `pcf8563_clkout_ops` and rate table entries for 32768, 1024, 32, and 1 Hz.

## Control flow
Probe validates I2C functionality, initializes regmap, marks the device wake-capable, programs the timer to the lowest frequency, clears status/interrupt flags, allocates the RTC, sets feature bits and range, requests a threaded alarm IRQ if available, enables wake/alarm features when IRQ or `wakeup-source` is present, registers the RTC, and optionally registers CLKOUT. Reads bulk-read status and calendar registers, reject low-voltage time, decode BCD, and update century polarity. Time set writes calendar registers and uses the learned century polarity when setting the month century bit. Alarm helpers read/write alarm registers and manage ST2 AIE/AF bits.

## Dependencies
The driver depends on I2C, regmap, RTC, BCD, OF, optional common clock support, and wakeup property handling. It uses `regmap_set_bits`, `regmap_clear_bits`, and bulk operations for register access.

## Integration points
I2C IDs include `pcf8563`, `rtc8564`, and `pca8565`; OF matches include NXP PCF8563/PCA8565, Epson RTC8564, and Micro Crystal RV8564. The RTC core consumes alarm and voltage-loss ioctl operations. The common clock framework can expose `pcf8563-clkout` and an OF clock provider.

## Risks
Century-bit semantics vary by chip, so the driver uses a heuristic tied to a 1970-2069 assumption. Low voltage forces `-EINVAL` on reads. Alarm is minute-resolution and seconds are always zero. Probe clears status and disables interrupts, which is appropriate for initialization but can discard pre-existing flags. Clock output is disabled before registration, so consumers must explicitly prepare it.

## Test/build signals
Signals include successful I2C probe, voltage-low reporting through `RTC_VL_READ`, alarm feature exposure only when IRQ or wakeup-source is present, alarm IRQ delivery and AF clearing, and optional CLKOUT rate/enable behavior under `CONFIG_COMMON_CLK`.
