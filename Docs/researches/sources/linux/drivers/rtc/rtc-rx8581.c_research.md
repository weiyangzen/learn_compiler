# Research: sources/linux/drivers/rtc/rtc-rx8581.c

## Purpose
This file implements an I2C RTC driver for Epson RX8571/RX8581 devices. It supports time read/set and exposes one or two NVRAM regions depending on the matched chip configuration.

## Important APIs and Data Structures
`struct rx85x1_config` packages a regmap config and NVRAM-region count. `rx8581_config` covers the 0x0f register map with one RAM byte, while `rx8571_config` covers a larger 0x1f map and an additional 16-byte user RAM window. `rx8581_rtc_ops` provides only `read_time` and `set_time`.

## Control Flow
Probe selects the config from OF data if present, initializes the I2C regmap, stores it as client data, allocates the RTC, configures range and start-time behavior, registers the RTC, and registers the configured nvmem regions. Time read checks VLF, clears/rechecks the update flag around a bulk time read, then converts BCD values. Time set stops the clock, bulk-writes BCD time fields, clears VLF, and restarts the clock.

## Dependencies
The file depends on I2C, regmap, OF match data, RTC APIs, BCD conversion, `ilog2()` for weekday bit decoding, and RTC nvmem registration.

## Integration Points
`module_i2c_driver(rx8581_driver)` registers the I2C driver with OF matches for `epson,rx8571` and `epson,rx8581`. NVMEM callbacks expose `rx85x1-` and, for RX8571, `rx8571-` regions through the RTC device.

## Risks
The update-flag loop can repeat indefinitely if hardware keeps setting UF. The driver assumes years are 2000-2099 and sets `set_start_time`, which may affect RTC core initialization behavior. NVMEM config objects are static but have `priv` assigned during probe, so concurrent multiple-device scenarios deserve attention. There is no alarm or voltage ioctl support despite alarm and flag registers being defined.

## Test and Build Signals
Runtime validation should include RX8571 and RX8581 OF data selection, VLF rejection, UF-stable read loops, set-time STOP/VLF handling, and nvmem read/write for both one-byte and 16-byte regions.
