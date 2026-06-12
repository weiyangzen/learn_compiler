# Research: sources/linux/drivers/iio/humidity/hts221_i2c.c

## Purpose
This file is the I2C bus front end for the HTS221 IIO driver. It creates an I2C regmap and delegates all sensor behavior to the shared HTS221 core.

## Important APIs/Data Structures
- `hts221_i2c_regmap_config` sets 8-bit registers/values and uses the I2C auto-increment bit for multi-byte reads and writes.
- `hts221_i2c_probe()` initializes regmap and calls `hts221_probe()`.
- Match tables cover ACPI `SMO9100`, OF `st,hts221`, and I2C ID `hts221`.

## Control Flow
On probe, the driver creates a devm I2C regmap. If regmap creation succeeds, it passes the device, IRQ, client name, and regmap to the shared core. Module registration is via `module_i2c_driver()`.

## Dependencies
Uses I2C, regmap-I2C, module/device ID helpers, and the HTS221 shared core namespace.

## Integration Points
Selected by `CONFIG_HTS221_I2C`; imports `IIO_HTS221`. The core handles IIO registration, PM, optional IRQ buffering, and all sensor attributes.

## Risks
The front end has no chip validation itself; all validation is deferred to core probe. Auto-increment flag placement must match HTS221 I2C protocol or multi-byte calibration/channel reads fail.

## Test/Build Signals
Build requires `REGMAP_I2C` and HTS221 core. Runtime signals are regmap initialization success and downstream `hts221_probe()` success, including WHOAMI validation.
