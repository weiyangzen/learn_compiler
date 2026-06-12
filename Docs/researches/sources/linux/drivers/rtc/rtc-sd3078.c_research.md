# Research: sources/linux/drivers/rtc/rtc-sd3078.c

## Purpose
This file implements an I2C RTC driver for the SD3078. It provides basic calendar read and write support through BCD registers.

## Important APIs and Data Structures
The driver uses an 8-bit regmap stored as I2C client data. Register constants cover seconds through year and three control registers. `sd3078_rtc_ops` includes `read_time` and `set_time`. Write-protection helpers encode the chip's three-key write-enable sequence, with write-protect disable guarded by the compile-time `WRITE_PROTECT_EN` macro.

## Control Flow
Probe checks I2C capability, initializes regmap, stores it on the client, allocates and registers an RTC device with range 2000-2099, and calls `sd3078_enable_reg_write()`. Reads bulk-load seven time registers, converts BCD fields, and handles 12-hour PM conversion. Writes encode the supplied time in BCD, force 24-hour mode, optionally enables/disables write access if `WRITE_PROTECT_EN` is enabled, and bulk-writes the time registers.

## Dependencies
Dependencies are the I2C subsystem, regmap, BCD helpers, RTC core, I2C ID `sd3078`, and OF compatible `whwave,sd3078`.

## Integration Points
The file integrates only with the RTC core as I2C driver `sd3078`. There is no alarm, nvmem, power-management, or interrupt integration in this driver.

## Risks
Write protection is disabled by default via `WRITE_PROTECT_EN 0`, and probe enables write access unconditionally. This is simple but may not be suitable for systems that require hardware write protection after setting time. The year range assumes 2000-2099. Error handling in the write-enable helper ignores regmap return values because it returns `void`.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_SD3078`, I2C, and regmap. Runtime checks should validate read/write round trips, 12-hour mode conversion, I2C error propagation in bulk operations, and correct behavior at the 2000 and 2099 range boundaries.
