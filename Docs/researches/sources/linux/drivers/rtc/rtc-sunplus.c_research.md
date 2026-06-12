# Research: sources/linux/drivers/rtc/rtc-sunplus.c

## Purpose
This file implements the Sunplus SP7021 RTC driver. It supports a 32-bit seconds counter, absolute alarm time, alarm IRQ/wakeup, clock and reset management, and optional battery trickle charger setup.

## Important APIs and Data Structures
`struct sunplus_rtc` stores the RTC device, resource pointer, clock, reset control, MMIO base, and IRQ. `sp_rtc_ops` provides read/set time, read/set alarm, and alarm IRQ enable. Register macros include timer, alarm, control write-mask bits, battery charging controls, and trim/reset registers.

## Control Flow
Probe maps the named `rtc` resource, requests the alarm IRQ, gets and enables the clock, deasserts reset, enables wakeup, allocates and registers the RTC, optionally configures trickle charging from DT properties, and sets the control bit that prevents RTC reset on system reset. Time reads and writes directly access seconds registers. Alarm set writes an absolute seconds value. Alarm IRQ enable writes control register mask/value pairs to enable or disable alarm, PMC wake, overdue alarm behavior, and reset protection. The IRQ handler reports `RTC_AF`. Remove disables wakeup, asserts reset, and disables the clock.

## Dependencies
Dependencies include named MMIO resource `rtc`, one IRQ, clock and reset providers, OF compatible `sunplus,sp7021-rtc`, optional DT properties `trickle-resistor-ohms` and `aux-voltage-chargeable`, and RTC core helpers.

## Integration Points
The driver integrates with RTC wakeup through IRQ wake in suspend/resume and with board power design through the trickle charger properties.

## Risks
Alarm set does not automatically enable the alarm; callers must use alarm enable. Battery charging values affect hardware power paths and must match board design. Time and alarm are limited to 32-bit seconds. Error exits after reset deassertion must reassert reset and disable the clock, which the current probe path handles through shared cleanup labels.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_SUNPLUS` and reset/clock support. Runtime tests should cover clock/reset cleanup, time read/write, alarm IRQ delivery, wake from suspend, valid and invalid trickle charger DT combinations, and range behavior near `U32_MAX`.
