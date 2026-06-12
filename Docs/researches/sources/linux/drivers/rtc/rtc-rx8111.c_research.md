# Research: sources/linux/drivers/rtc/rtc-rx8111.c

## Purpose
This file implements an I2C RTC driver for Epson RX8111. It provides time read/set and voltage-low ioctl reporting, with many hardware bit fields modeled through regmap fields for future or internal control.

## Important APIs and Data Structures
`struct rx8111_data` stores the regmap, allocated regmap fields, device, and RTC device pointer. `enum rx8111_regfield` and `rx8111_regfields` describe individual bits in extension, flag, control, power-switch, and status registers. `rx8111_rtc_ops` includes `read_time`, `set_time`, and `ioctl`.

## Control Flow
Probe allocates state, initializes the I2C regmap, allocates every regmap field, allocates the RTC, assigns ops/range, clears alarm support, and registers the RTC. Time read checks XST, VLF, and STOP before bulk-reading BCD time registers. Time set clears XST/VLF, stops the clock through a regmap field, writes the time block, and restarts the clock. The voltage ioctl combines VLF with backup-low status from the status monitor.

## Dependencies
The driver depends on I2C, regmap, regmap-field helpers, bitfield helpers, BCD conversion, RTC APIs, and OF matching.

## Integration Points
`module_i2c_driver(rx8111_driver)` registers the I2C driver for `epson,rx8111`. It intentionally disables RTC alarm support with `clear_bit(RTC_FEATURE_ALARM, rtc->features)` even though alarm registers are defined.

## Risks
`devm_kmalloc()` does not zero the private structure, so all fields must be initialized before use. No IRQ or alarm path exists yet, despite many alarm/timestamp registers being defined. Weekday conversion uses `ffs(buf[3]) - 1`, which returns `-1` if hardware weekday is zero. If time bulk write fails after STOP is set, the code deliberately leaves the clock stopped until a later successful set.

## Test and Build Signals
Build signals are successful regmap-field allocation and RTC registration. Runtime tests should cover XST/VLF/STOP rejection, set-time restart behavior after successful writes, ioctl reporting for VLF and backup-low, and probe failure behavior if any regmap field allocation fails.
