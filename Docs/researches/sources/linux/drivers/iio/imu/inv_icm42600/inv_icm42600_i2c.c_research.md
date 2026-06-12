# Research: sources/linux/drivers/iio/imu/inv_icm42600/inv_icm42600_i2c.c

## Purpose
This file is the I2C transport module for the ICM-426xx driver. It matches I2C and device-tree IDs, creates an I2C regmap, applies I2C-specific interface register setup, and delegates common initialization to the core driver.

## Important APIs/data structures
- `inv_icm42600_probe()` is the I2C probe entry point.
- `inv_icm42600_i2c_bus_setup()` configures interface and drive registers for I2C use.
- `inv_icm42600_id[]` and `inv_icm42600_of_matches[]` map device names/compatible strings to `enum inv_icm42600_chip`.
- `inv_icm42600_driver` registers the `i2c_driver`.

## Control flow
Probe verifies SMBus I2C block functionality, obtains chip match data, initializes `devm_regmap_init_i2c()` with the shared ICM42600 regmap config, and calls `inv_icm42600_core_probe()`. The bus setup callback enables I3C-related filtering without checking the first write result because it can affect ACK visibility, clears I3C-only mode, sets I2C/SPI slew rates, and disables the SPI bus through `INTF_CONFIG0`.

## Dependencies
The file depends on the I2C core, mod device tables, firmware property matching, regmap I2C support, and shared definitions from `inv_icm42600.h`, including PM ops, register masks, regmap config, chip IDs, and `inv_icm42600_core_probe()`.

## Integration points
It is selected by the ICM42600 I2C Kconfig/module path and imports the `IIO_ICM42600` namespace. Common core code supplies runtime PM, IIO devices, IRQ handling, and sensor configuration after this transport has established bus access.

## Risks
The intentionally unchecked `REG_INTF_CONFIG6` write can hide a real transport error, although the following writes still validate the bus. Match data is mandatory; missing OF/I2C table data returns `-EINVAL`. Bus register programming must not accidentally leave SPI enabled on shared pins.

## Test/build signals
Build signals are successful `inv-icm42600-i2c` module compilation with `REGMAP_I2C`. Runtime signals include probe success on supported compatibles, correct WHOAMI validation in core, and stable I2C transactions after SPI is disabled and drive configuration is applied.
