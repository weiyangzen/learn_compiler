# Research: sources/linux/drivers/iio/imu/inv_icm45600/inv_icm45600_i2c.c

## Purpose
This file is the I2C transport module for ICM-456xx devices. It matches I2C and OF IDs, creates an 8-bit I2C regmap, and invokes the shared core probe.

## Important APIs/data structures
- `inv_icm45600_probe()` is the I2C probe entry point.
- `inv_icm45600_regmap_config` declares 8-bit transport registers and values.
- `inv_icm45600_id[]` and `inv_icm45600_of_matches[]` bind supported chip variants to exported `chip_info` structures.
- `inv_icm45600_driver` registers the `i2c_driver`.

## Control flow
Probe checks SMBus block support, retrieves match data as a `struct inv_icm45600_chip_info *`, initializes `devm_regmap_init_i2c()`, and calls `inv_icm45600_core_probe()` with reset enabled and no bus setup callback. The core then wraps this regmap with its virtual 16-bit register bus.

## Dependencies
It depends on I2C, regmap I2C, module device tables, and shared `inv_icm45600.h` exports for chip info, PM ops, and core probe.

## Integration points
The module imports the `IIO_ICM45600` namespace. It supplies transport access and chip identity to the common module, which handles regulators, IRQ, reset, IIO devices, FIFO, and PM.

## Risks
Missing match data returns `-ENODEV`, so every ID/compatible must provide a valid `chip_info` pointer. I2C probe always requests reset; any bus condition that cannot tolerate reset must be handled before core call. The transport regmap is only 8-bit; indirect access is handled by core wrapping, not by this module.

## Test/build signals
Build signals are successful `inv-icm45600-i2c` module compilation and namespace import. Runtime signals include probe on supported compatibles, successful WHOAMI validation, working direct registers through the core custom regmap, and registered accel/gyro IIO devices.
