# Research: sources/linux/drivers/iio/accel/adxl313_i2c.c

## Purpose
`adxl313_i2c.c` is the I2C transport frontend for the ADXL312/ADXL313/ADXL314 shared IIO core. It supplies per-variant I2C regmap configuration, device match tables, and the I2C probe function that delegates sensor behavior to `adxl313_core_probe()`.

## Important APIs/Data Structures
- `adxl31x_i2c_regmap_config[]` contains one regmap config per chip type, with 8-bit registers/values, variant-specific access tables, volatility callback, `max_register = 0x39`, and MAPLE cache.
- `adxl313_i2c_id[]` maps legacy I2C IDs to `adxl31x_chip_info[]` entries.
- `adxl313_of_match[]` maps device-tree compatibles `adi,adxl312`, `adi,adxl313`, and `adi,adxl314`.
- `adxl313_i2c_probe()` obtains match data, initializes I2C regmap, and calls the core probe without a bus-specific setup callback.
- `module_i2c_driver()` registers the I2C driver.

## Control Flow
On I2C device binding, the probe retrieves the matched chip info via `i2c_get_match_data()`, initializes a managed regmap using the configuration indexed by chip type, reports regmap initialization errors, and passes the device, regmap, and chip metadata to `adxl313_core_probe()`. The core then handles reset, identity checks, IIO channel setup, event/FIFO behavior, and registration.

## Dependencies
- I2C device model and OF/I2C device ID matching.
- Regmap I2C support selected by `CONFIG_ADXL313_I2C`.
- Shared declarations and exported symbols from `adxl313.h`/`adxl313_core.c`.

## Integration Points
- Built as `adxl313_i2c.o` when `CONFIG_ADXL313_I2C` is enabled.
- Imports namespace `IIO_ADXL313`.
- Binds firmware-described I2C devices to the common ADXL313 IIO implementation.

## Risks
- `chip_data` is assumed present; a match-table problem would lead to invalid indexing.
- Variant-specific regmap tables must match the selected chip or legal registers may be rejected.
- No transport-specific setup is needed for I2C, so any future I2C mode quirks must be added before core probe.

## Test/Build Signals
- Requires `CONFIG_I2C`, `CONFIG_REGMAP_I2C`, `CONFIG_ADXL313_I2C`, and the selected core.
- Build should produce `adxl313_i2c` plus `adxl313_core`.
- Probe tests should verify all three I2C IDs and OF compatibles select the correct chip info and regmap table.
