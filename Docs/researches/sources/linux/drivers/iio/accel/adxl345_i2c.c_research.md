# Research: sources/linux/drivers/iio/accel/adxl345_i2c.c

## Purpose
`adxl345_i2c.c` is the I2C transport frontend for the shared ADXL345/ADXL375 IIO core. It provides I2C regmap setup, device match tables, chip scale metadata, and a probe function that delegates all sensor behavior to `adxl345_core_probe()`.

## Important APIs/Data Structures
- `adxl345_i2c_regmap_config` uses 8-bit registers and values, the shared volatility callback, and MAPLE cache.
- `adxl345_i2c_info` and `adxl375_i2c_info` provide per-chip names and scale constants.
- I2C, OF, and ACPI match tables bind `adxl345`, `adxl375`, `adi,adxl345`, `adi,adxl375`, and ACPI ID `ADS0345`.
- `adxl345_i2c_probe()` initializes regmap and calls `adxl345_core_probe()` with `fifo_delay_default = false` and no bus setup callback.
- `module_i2c_driver()` registers the driver.

## Control Flow
On binding, probe creates a managed I2C regmap. If that fails, it returns a `dev_err_probe()` error. Otherwise it calls the shared core probe. The core obtains the matched chip info through device match data, configures the sensor, sets up optional IRQ/buffer support, and registers the IIO device.

## Dependencies
- I2C device model, OF and ACPI matching.
- Regmap I2C support.
- Shared ADXL345 core exports under namespace `IIO_ADXL345`.

## Integration Points
- Built as `adxl345_i2c.o` when `CONFIG_ADXL345_I2C` is enabled.
- Imports the shared core namespace and relies on Kconfig selecting `ADXL345`.
- Provides the I2C binding path for ADXL345/ADXL375 devices while leaving IIO functionality in the core.

## Risks
- ADXL345 and ADXL375 share the same ACPI ID mapping in this file only for ADXL345 scale metadata; board descriptions must be precise where the variant matters.
- No frontend-specific setup runs for I2C, so transport quirks would need to be added here before core probe.
- Regmap has no explicit access table in this frontend, relying on the core volatility helper and normal register access.

## Test/Build Signals
- Requires `CONFIG_I2C`, `CONFIG_REGMAP_I2C`, and `CONFIG_ADXL345_I2C`.
- Build should produce `adxl345_i2c` and `adxl345_core`.
- Probe checks should verify I2C, OF, and ACPI matching and scale reporting for ADXL345 versus ADXL375.
