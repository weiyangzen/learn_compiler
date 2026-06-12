# Research: sources/linux/drivers/iio/chemical/bme680_i2c.c

## Purpose
This file is the I2C transport wrapper for the Bosch BME680 shared IIO core. It creates an I2C regmap and delegates all sensor behavior to `bme680_core_probe()`.

## Important APIs/data structures
`bme680_i2c_probe()` initializes `bme680_regmap_config` with `devm_regmap_init_i2c()` and passes the device, regmap, and optional I2C ID name to the core. Match tables cover I2C ID `bme680` and OF compatible `bosch,bme680`.

## Control flow
Probe creates the regmap, logs and returns any regmap initialization error, derives a name from the I2C ID when available, and calls the shared core. Module registration uses `module_i2c_driver()`.

## Dependencies
The wrapper depends on I2C, regmap I2C support, the BME680 header/core exports, and the shared PM ops.

## Integration points
It imports the `IIO_BME680` namespace and attaches `bme680_dev_pm_ops` to the I2C driver. All IIO channels, buffer handling, regulators, and measurement logic live in the core.

## Risks
If no I2C device ID is present, the name passed to the core can be `NULL`. Address selection is hardware dependent on SDO, and the comment warns the pin must not float.

## Test/build signals
Build with `CONFIG_BME680_I2C`, I2C, and REGMAP_I2C. Runtime checks include regmap creation, compatible/ID binding, core probe success, and PM callbacks reached through the I2C device.
