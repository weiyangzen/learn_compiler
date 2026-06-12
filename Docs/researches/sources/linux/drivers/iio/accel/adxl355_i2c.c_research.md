# Research: sources/linux/drivers/iio/accel/adxl355_i2c.c

## Purpose
`adxl355_i2c.c` is the I2C transport frontend for the shared ADXL355/ADXL359 IIO core. It supplies the I2C regmap configuration, match tables, and probe function that passes matched chip metadata to `adxl355_core_probe()`.

## Important APIs/Data Structures
- `adxl355_i2c_regmap_config` uses 8-bit registers/values, `max_register = 0x2F`, and the core-exported readable/writeable access tables.
- `adxl355_i2c_id[]` maps `adxl355` and `adxl359` I2C IDs to `adxl35x_chip_info[]`.
- `adxl355_of_match[]` maps `adi,adxl355` and `adi,adxl359` compatibles to the same chip info table.
- `adxl355_i2c_probe()` retrieves match data, initializes managed I2C regmap, and calls the shared core probe.
- `module_i2c_driver()` registers the transport driver.

## Control Flow
On I2C binding, probe obtains chip metadata with `i2c_get_match_data()` and rejects the device if none is present. It then initializes an I2C regmap constrained by the exported access tables. Regmap errors are logged and returned. On success, it calls `adxl355_core_probe()` to perform device validation, reset, IIO channel setup, triggered-buffer setup, optional DRDY trigger registration, and IIO registration.

## Dependencies
- I2C device model and OF/I2C match tables.
- Regmap I2C support.
- Shared ADXL355 core symbols under namespace `IIO_ADXL355`.

## Integration Points
- Built as `adxl355_i2c.o` when `CONFIG_ADXL355_I2C` is enabled.
- Imports `IIO_ADXL355`.
- Provides the I2C binding path for ADXL355/ADXL359 devices described by board data or device tree.

## Risks
- Missing match data produces `-ENODEV`; all supported IDs/compatibles must carry `.data`.
- Access-table limits come from the core; transport changes must preserve those exported tables.
- No I2C-specific setup callback exists, so any future bus quirk must be handled before core probe.

## Test/Build Signals
- Requires `CONFIG_I2C`, `CONFIG_REGMAP_I2C`, and `CONFIG_ADXL355_I2C`.
- Build should produce `adxl355_i2c` and `adxl355_core`.
- Probe tests should cover both ADXL355 and ADXL359 matches, regmap initialization failure paths, and optional DRDY IRQ integration through the core.
