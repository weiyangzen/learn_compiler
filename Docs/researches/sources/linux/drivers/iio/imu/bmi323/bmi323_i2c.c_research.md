# Research: sources/linux/drivers/iio/imu/bmi323/bmi323_i2c.c

## Purpose
This file provides the I2C transport wrapper for the Bosch BMI323 IMU. It adapts BMI323-specific I2C dummy-byte read behavior to regmap and then delegates all sensor behavior to the shared BMI323 core.

## Important APIs/Data Structures
- `struct bmi323_i2c_priv` stores the `i2c_client` and a receive buffer large enough for the FIFO payload plus BMI323 I2C dummy bytes.
- `bmi323_regmap_i2c_read()` issues a two-message I2C transaction and strips the two dummy bytes before returning payload data to regmap.
- `bmi323_regmap_i2c_write()` writes register plus payload through `i2c_smbus_write_i2c_block_data()`.
- `bmi323_regmap_bus` and `bmi323_i2c_regmap_config` describe 8-bit registers, 16-bit little-endian values, and the maximum register.
- `bmi323_i2c_probe()` initializes regmap and calls `bmi323_core_probe()`.

## Control Flow
The I2C probe allocates private transport state, initializes a custom regmap bus, and passes control to the BMI323 core. Reads are implemented as address write followed by read of `val_size + BMI323_I2C_DUMMY`; the leading dummy bytes are skipped. Writes take regmap's register-prefixed buffer and send the payload as an I2C block write.

## Dependencies
- Depends on Linux I2C core, SMBus block write support, regmap, module/device ID helpers, and `bmi323.h`.
- Imports the core namespace `IIO_BMI323`.
- Uses `bmi323_core_pm_ops` for driver power-management callbacks.

## Integration Points
- Matches `bosch,bmi323` device tree nodes, `"bmi323"` I2C IDs, and ACPI `"BOSC0200"`.
- The ACPI match intentionally overlaps with some BMC150 systems; the core chip-ID path is expected to reject non-BMI323 devices.
- Supplies the regmap consumed by `bmi323_core_probe()`.

## Risks
- The I2C read path maps any nonnegative `i2c_transfer()` result to success, so a short transfer would not be distinguished from a full two-message transfer.
- The shared receive buffer must remain large enough for all regmap reads, especially FIFO reads.
- The `"BOSC0200"` ACPI ID can bind to non-BMI323 hardware until core validation fails.

## Test/Build Signals
- Build with the BMI323 I2C driver enabled and confirm namespace import resolves.
- Runtime signals include successful regmap initialization, correct stripping of two dummy bytes, core probe success, and no chip-ID false positives on systems using the shared ACPI ID.
