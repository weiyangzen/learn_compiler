# Research: sources/linux/drivers/staging/iio/addac/Kconfig

## Purpose
This file defines configuration for staging analog/digital bidirectional converter drivers, specifically the ADT7316/ADT7516 family and its SPI/I2C bus wrappers.

## Important APIs/Data Structures
`config ADT7316` enables the shared core driver and depends on `GPIOLIB || COMPILE_TEST`. `config ADT7316_SPI` depends on `SPI && ADT7316` and defaults to `y`. `config ADT7316_I2C` depends on `I2C && ADT7316`.

## Control Flow
Selecting the core builds `adt7316.o`; selecting a bus wrapper builds `adt7316-spi.o` or `adt7316-i2c.o`, each of which calls the shared `adt7316_probe()` core.

## Dependencies
The core needs GPIO support for optional LDAC. Bus wrappers add SPI or I2C dependencies. IIO visibility is inherited from the staging IIO top-level menu.

## Integration Points
The Kconfig symbols coordinate a split driver architecture: one shared IIO implementation plus separate physical bus adapters.

## Risks
Enabling the core without any bus wrapper builds shared code that cannot bind hardware by itself. The SPI wrapper default `y` under `ADT7316` may surprise configurations that only need I2C.

## Test/Build Signals
Signals include visible core and bus options, `adt7316.o` building for the core, and matching `adt7316_spi`/`adt7316_i2c` modules when wrappers are modular.
