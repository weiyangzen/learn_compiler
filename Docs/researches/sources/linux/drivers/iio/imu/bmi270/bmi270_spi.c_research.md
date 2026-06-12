# Research: sources/linux/drivers/iio/imu/bmi270/bmi270_spi.c

## Purpose

This file is the SPI transport wrapper for the Bosch BMI260/BMI270 IIO driver. It provides a custom regmap bus that accounts for the BMI270 SPI dummy byte on reads, maps firmware/device IDs to chip metadata, and delegates to the shared BMI270 core.

## Important APIs/Data Structures

- `bmi270_regmap_spi_read()` performs SPI write-then-read using the register buffer including the configured read flag and pad byte.
- `bmi270_regmap_spi_write()` removes the read-only pad byte before issuing an SPI write.
- `bmi270_regmap_bus` supplies the custom read/write callbacks to regmap.
- `bmi270_spi_regmap_config` uses 8-bit registers/values, 8 pad bits, and `BIT(7)` as the read flag.
- `bmi270_spi_probe()` obtains chip info, creates the custom regmap, and calls `bmi270_core_probe()`.
- SPI ID and OF match tables cover BMI260 and BMI270.

## Control Flow

- SPI probe requires match data. It initializes regmap with `devm_regmap_init()` and the custom bus because generic SPI regmap handling does not remove the write pad byte in the required way.
- Reads include a dummy byte after the command, matching the BMI270 SPI protocol.
- Writes shift the data buffer down by one byte to skip the pad before sending.
- After regmap setup, all chip initialization and IIO registration happens in the core.

## Dependencies

- Depends on SPI, regmap, IIO headers, PM helpers, module/device tables, and `bmi270.h`.
- Imports namespace `IIO_BMI270`.

## Integration Points

- Binds through SPI IDs or OF compatibles `"bosch,bmi260"` and `"bosch,bmi270"`.
- Installs shared `bmi270_core_pm_ops`.
- Reuses the core firmware-upload, trigger, event, and buffer implementation.

## Risks

- `bmi270_regmap_spi_write()` mutates the regmap-provided data buffer to remove the pad byte. This relies on regmap providing a writable buffer with the expected layout.
- The custom SPI read/write behavior is necessary for dummy-byte handling; switching to generic `devm_regmap_init_spi()` would likely break reads or writes.
- The SPI driver name is `"bmi270"` while the I2C driver name is `"bmi270_i2c"`; userspace/module expectations should account for that.

## Test/Build Signals

- Build signal: `CONFIG_BMI270_SPI` should compile and link against core exports.
- Probe signal: SPI/OF matched devices should initialize the custom regmap and reach `bmi270_core_probe()`.
- Runtime signal: chip ID read and firmware upload are the first practical checks of dummy-byte and write-pad handling.
