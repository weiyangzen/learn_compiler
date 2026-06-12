# Research: sources/linux/drivers/hwmon/atxp1.c

## Purpose
This I2C hwmon driver supports the Attansic ATXP1 chip for CPU VID control and two GPIO registers. The chip is not autodetected; board code or userspace must instantiate the I2C device at a supported address.

## Important APIs and Data Structures
`struct atxp1_data` stores the I2C client, update mutex, one-second cache metadata, cached VID/CPU VID/GPIO registers, and detected VRM version. The driver exposes three custom sysfs attributes: `cpu0_vid`, `gpio1`, and `gpio2`.

Key helpers are `atxp1_update_device()`, `cpu0_vid_show/store()`, `gpio1_show/store()`, and `gpio2_show/store()`. It uses `i2c_smbus_read_byte_data()`, `i2c_smbus_write_byte_data()`, `vid_from_reg()`, `vid_to_reg()`, `vid_which_vrm()`, and `devm_hwmon_device_register_with_groups()`.

## Control Flow
Probe allocates state, detects the CPU VRM, accepts only VRM 9.0 or 9.1, initializes the mutex, and registers the hwmon attribute group. Reads refresh all cached registers if older than one second or invalid. `cpu0_vid_store()` parses a millivolt target, rounds it to 25 mV steps, converts it to a VID code, and writes each intermediate VID step with output enable set to improve stability.

GPIO stores parse hex values, mask them to the register width, write changed values, and invalidate the cache.

## Dependencies
The driver depends on I2C SMBus byte access, hwmon group registration, `hwmon-vid` VRM conversion helpers, mutexes, jiffies, and explicit I2C device instantiation. It advertises `I2C_CLASS_HWMON` and an `atxp1` I2C id table.

## Integration Points
The integration surface is a classic hwmon sysfs group rather than `hwmon_ops`. `cpu0_vid` writes can affect CPU core voltage, while GPIO attributes expose raw chip control registers. The driver is loaded through `module_i2c_driver()`.

## Risks
Changing CPU VID is inherently risky and depends on correct VRM detection. The write loop ignores individual SMBus write return values. The cache refresh also stores read return values into `u8` fields without checking for negative errors. The chip is not probed automatically, reducing accidental binding but requiring correct instantiation.

The local source has a duplicated `return err;` line in `gpio2_store()` and a log message that says `GPIO1` while writing GPIO2.

## Test/Build Signals
Build should cover I2C, hwmon groups, and hwmon-vid helpers. Runtime tests need real or emulated I2C access, verifying cache invalidation, VID conversion, GPIO masking, unsupported VRM rejection, and clean registration under the explicit `atxp1` device id.
