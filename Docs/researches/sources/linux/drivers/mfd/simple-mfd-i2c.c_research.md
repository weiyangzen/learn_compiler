# Research: sources/linux/drivers/mfd/simple-mfd-i2c.c

## Purpose

This file is a generic I2C MFD parent driver for simple register-mapped devices. It creates a shared I2C regmap and then either populates Device Tree child nodes or registers a fixed set of MFD cells selected by compatible string.

## Important APIs/Data Structures

- `regmap_config_8r_8v` is the default 8-bit register, 8-bit value regmap layout.
- `simple_mfd_i2c_probe()` is the only probe path and handles regmap setup plus child creation.
- `struct simple_mfd_data` instances describe optional chip-specific regmap settings and fixed MFD cells.
- `sy7636a_cells`, `max5970_cells`, `max77705_sensor_cells`, and `spacemit_p1_cells` define child devices for supported compatibles.
- `simple_mfd_i2c_of_match[]` maps compatible strings to optional `struct simple_mfd_data`.

## Control Flow

On I2C probe, the driver obtains match data from the device. If no data or no regmap configuration is provided, it uses the default 8/8 regmap. It initializes the regmap with `devm_regmap_init_i2c()`. If no fixed MFD cells are present, it calls `devm_of_platform_populate()` so DT children become platform devices. Otherwise it calls `devm_mfd_add_devices()` with the fixed cell list.

## Dependencies

The file depends on the I2C core, regmap I2C support, MFD core, firmware property matching, and OF platform population. It includes the local `simple-mfd-i2c.h` header for the match-data contract.

## Integration Points

Child drivers get the shared regmap through the parent device context. DT-only simple devices use child nodes directly, while named devices such as SY7636A, MAX5970/MAX5978, MAX77705 battery monitor, and Spacemit P1 expose stable platform child names for regulator, IIO, LED, battery, hwmon, RTC, and temperature drivers.

## Risks

The default regmap assumes 8-bit registers and values, so a compatible without explicit match data must really match that layout. Fixed-cell devices do not call OF population, so child-driver binding depends on the cell names and `of_compatible` data supplied in this file. The regmap pointer is not stored explicitly by this driver, relying on normal regmap/devres lookup patterns from children.

## Test/Build Signals

Build signals include successful compilation with `struct simple_mfd_data` and all child MFD cell names. Runtime tests should verify each compatible initializes the expected regmap shape, creates either DT children or fixed MFD cells, and reports `Failed to add child devices` only on real child registration failures.
