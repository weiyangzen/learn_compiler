# Research: sources/linux/drivers/iio/common/st_sensors/Kconfig

## Purpose
Defines hidden Kconfig symbols for the STMicroelectronics common sensor support libraries used by concrete ST IIO sensor drivers.

## Important APIs/Data Structures
- `IIO_ST_SENSORS_I2C` is a tristate helper symbol selecting `REGMAP_I2C`.
- `IIO_ST_SENSORS_SPI` is a tristate helper symbol selecting `REGMAP_SPI`.
- `IIO_ST_SENSORS_CORE` is a tristate helper symbol for common core helpers.

## Control Flow
There is no runtime control flow. Other drivers select these symbols to pull in the bus-specific and core common modules.

## Dependencies
The I2C and SPI helper symbols depend indirectly on regmap bus backends through `select REGMAP_I2C` and `select REGMAP_SPI`.

## Integration Points
This file integrates with the ST common Makefile: selected symbols determine whether `st_sensors_i2c.o`, `st_sensors_spi.o`, or the composite `st_sensors.o` library is built.

## Risks
Because these are hidden helper symbols, concrete sensor drivers must select the right combination. Missing `IIO_BUFFER` or `IIO_TRIGGER` config affects which pieces are linked into `st_sensors.o` through the Makefile rather than this Kconfig file.

## Test/Build Signals
Build signals are Kconfig resolution and object inclusion for ST I2C, SPI, and core helpers. There are no direct runtime tests in this file.
