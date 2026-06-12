# Research: sources/linux/drivers/iio/accel/adxl355.h

## Purpose
`adxl355.h` defines the shared interface for the ADXL355/ADXL359 IIO core and its I2C/SPI frontends. It provides chip-type identifiers, fractional scale/offset representation, chip metadata, exported regmap access tables, exported chip info, and the core probe prototype.

## Important APIs/Data Structures
- `enum adxl355_device_type` distinguishes `ADXL355` and `ADXL359`.
- `struct adxl355_fractional_type` stores integer and decimal components for IIO scale/offset values.
- `struct adxl355_chip_info` stores device name, expected part ID, acceleration scale, and temperature offset.
- `adxl355_readable_regs_tbl` and `adxl355_writeable_regs_tbl` are exported regmap access tables implemented by the core.
- `adxl35x_chip_info[]` exports per-chip metadata to bus frontends.
- `adxl355_core_probe()` is the shared probe entry used after transport regmap initialization.

## Control Flow
Bus frontends include this header, select a matched `adxl35x_chip_info[]` entry, initialize an I2C or SPI regmap with the exported access tables, and call `adxl355_core_probe()`. The core uses the chip metadata to validate IDs and expose correct scale/temperature offset values.

## Dependencies
- Regmap types from `<linux/regmap.h>`.
- Shared implementation in `adxl355_core.c`.
- I2C/SPI frontends that consume the exported chip info and access tables.

## Integration Points
- Used by `adxl355_core.c`, `adxl355_i2c.c`, and `adxl355_spi.c`.
- Defines namespace `IIO_ADXL355` exports consumed by transport modules.
- Supports ADXL355 and ADXL359 variants through one common core.

## Risks
- Variant-specific scale and temperature offset values are user-visible; wrong match data gives incorrect IIO conversions.
- The expected `part_id` is defined here but the current core warning path checks against the ADXL355 value directly, making variant validation a maintenance point.
- Access table declarations must stay synchronized with core register definitions.

## Test/Build Signals
- Both I2C and SPI frontends should compile against this header and resolve `IIO_ADXL355` exports.
- ADXL355 and ADXL359 matches should pass distinct `chip_info` metadata into the core.
- Scale/offset sysfs values should reflect the selected variant.
