# Research: sources/linux/drivers/rtc/rtc-rx8010.c

## Purpose
This file implements an I2C RTC driver for the Epson RX8010SJ. It supports timekeeping, alarms, voltage-loss reporting, update/alarm/periodic IRQ handling, and reserved-register initialization.

## Important APIs and Data Structures
`struct rx8010_data` stores the regmap, RTC device, and cached control register. `rx8010_rtc_ops` provides time, alarm, alarm IRQ enable, and ioctl callbacks. `rx8010_regmap_config` defines an 8-bit register/value I2C regmap.

## Control Flow
Probe allocates state, initializes the regmap, runs `rx8010_init()` to write reserved registers and clear pending flags, allocates the RTC, optionally requests a threaded IRQ, marks alarm unsupported if no IRQ exists, and registers the device. Time reads reject VLF and bulk-read date registers. Time sets STOP, writes the time block, clears STOP, and clears VLF. Alarm programming disables active interrupt bits, clears AF, writes minute/hour and day/weekday alarm fields, selects day alarm mode, and reenables AIE/UIE as needed.

## Dependencies
The file depends on I2C, regmap, BCD helpers, bit operations, RTC class APIs, and IRQ threading. OF matching is provided for `epson,rx8010`.

## Integration Points
`module_i2c_driver(rx8010_driver)` registers the I2C driver. The threaded IRQ handler reports `RTC_PF`, `RTC_AF`, and `RTC_UF` events to the RTC core and clears hardware flags. `RTC_VL_READ` exposes VLF through the RTC ioctl path.

## Risks
The cached `ctrlreg` must match the hardware control register across alarm operations. Weekday handling uses `ffs()` and may be off by one if hardware weekday bit conventions change. Alarm day handling writes two registers then handles the AE bit separately, so partial failures can leave mismatched alarm state. No wakeup integration is implemented despite IRQ support.

## Test and Build Signals
Runtime validation should include reserved register initialization, read-time VLF rejection, set-time VLF clearing, alarm IRQ delivery and flag clearing, operation with no IRQ clearing alarm feature support, and `RTC_VL_READ` correctness.
