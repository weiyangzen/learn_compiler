# Research: sources/linux/drivers/iio/accel/bma220_i2c.c

## Purpose
This is the I2C transport wrapper for Bosch BMA220. It creates the I2C regmap, invokes the common core probe, and enables the device watchdog for I2C operation.

## Important APIs/data structures
`bma220_i2c_probe()` uses exported `bma220_i2c_regmap_config` and `bma220_common_probe()`. `bma220_set_wdt()` writes `BMA220_REG_WDT` using the watchdog mask and `BMA220_WDT_1MS` value.

## Control flow
Probe initializes an I2C regmap, calls the shared core with `client->irq`, and after successful common probe programs the watchdog to 1 ms. The module registers an I2C driver with OF and I2C ID matching.

## Dependencies
The file depends on Linux I2C, regmap, bitfield helpers, module/device tables, and `bma220.h`. It imports namespace `IIO_BOSCH_BMA220`.

## Integration points
It matches `"bosch,bma220"` and I2C ID `"bma220"`. Runtime behavior after probe is controlled by `bma220_core.c`; this wrapper contributes only bus setup and watchdog policy.

## Risks
The watchdog is configured after the IIO device is registered by common probe, so a watchdog write failure fails the overall probe after core setup has occurred. I2C register addressing depends on the shifted regmap config exported by the core.

## Test/build signals
Build signals include namespace import and I2C driver registration. Runtime signals are I2C regmap creation, successful common probe, watchdog register update, and normal core IIO behavior.
