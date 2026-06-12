# Research: sources/linux/drivers/iio/light/st_uvis25_i2c.c

## Purpose
This file is the I2C transport front end for the ST UVIS25 UV sensor. It creates an I2C regmap with UVIS25 auto-increment flags and delegates all sensor behavior to the shared core.

## Important APIs/data structures
`st_uvis25_i2c_regmap_config` sets 8-bit registers, 8-bit values, and uses `UVIS25_I2C_AUTO_INCREMENT` for both read and write flag masks. `st_uvis25_i2c_probe()` is the only functional path: it initializes the regmap with `devm_regmap_init_i2c()` and calls `st_uvis25_probe()`.

## Control flow
On I2C probe, the driver allocates the regmap, reports and returns any regmap initialization error, then passes `&client->dev`, `client->irq`, and the regmap into the core probe. Device removal is fully devm/core-managed through the module I2C driver infrastructure.

## Dependencies
The file depends on I2C, mod_devicetable, regmap, module support, and `st_uvis25.h`. Runtime behavior depends on the core module exported in namespace `IIO_UVIS25`.

## Integration points
It binds via OF compatible `st,uvis25` and I2C id `uvis25`. The `i2c_driver` is named `st_uvis25_i2c`, attaches `st_uvis25_pm_ops`, and imports the `IIO_UVIS25` namespace.

## Risks
The front end is thin, so most failures come from regmap setup, missing core namespace linkage, or incorrect bus flag masks. A wrong auto-increment flag would affect multi-byte core reads and buffered operation.

## Test/build signals
Build signals include `module_i2c_driver(st_uvis25_driver)`, OF and I2C device tables, `MODULE_IMPORT_NS("IIO_UVIS25")`, and GPL v2 metadata. Runtime testing should confirm I2C probe reaches the core, IRQ is forwarded, and suspend/resume PM ops link correctly.
