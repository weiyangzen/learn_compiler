# Research: sources/linux/drivers/iio/gyro/fxas21002c_i2c.c

## Purpose
This file provides the I2C transport wrapper for the shared FXAS21002C gyroscope core.

## Important APIs/Data Structures
- `fxas21002c_regmap_i2c_conf` defines 8-bit register and value widths with maximum register `FXAS21002C_REG_CTRL3`.
- `fxas21002c_i2c_probe()` initializes an I2C regmap and calls `fxas21002c_core_probe()`.
- `fxas21002c_i2c_remove()` delegates teardown to `fxas21002c_core_remove()`.
- I2C and OF match tables expose `"fxas21002c"` and `"nxp,fxas21002c"`.

## Control Flow
Probe creates the devm regmap, returns any allocation error, and passes the device, regmap, IRQ, and I2C name to the shared core. Remove calls the common remove function.

## Dependencies
The wrapper depends on I2C, regmap I2C, module/device matching, and the `IIO_FXAS21002C` exported core namespace.

## Integration Points
Kconfig `FXAS21002C_I2C` selects `REGMAP_I2C`. The driver shares common PM ops through `.pm = pm_ptr(&fxas21002c_pm_ops)` and imports the core namespace.

## Risks
The wrapper's correctness mainly depends on regmap creation and the core handling the IRQ/name. If the bus regmap max register drifts from the core register map, later field access may fail.

## Test/Build Signals
Build with `CONFIG_FXAS21002C_I2C` and namespace import validation. Runtime signals include successful I2C regmap initialization, core probe success, OF/I2C matching, and clean remove.
