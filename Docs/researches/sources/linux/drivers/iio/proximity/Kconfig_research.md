# Research: sources/linux/drivers/iio/proximity/Kconfig

## Purpose
This Kconfig file defines build-time configuration options for IIO lightning, proximity, distance, PIR, capacitive, ultrasonic, and time-of-flight sensor drivers.

## Important APIs/Data Structures
The file is declarative Kconfig rather than C code. It defines symbols such as `AS3935`, `CROS_EC_MKBP_PROXIMITY`, `HX9023S`, `ISL29501`, `LIDAR_LITE_V2`, `SX_COMMON`, `SX9310`, `SX9324`, `SX9360`, `SX9500`, `VCNL3020`, `VL53L0X_I2C`, `VL53L1X_I2C`, and `AW96103`. Dependencies and selected helper features include `SPI`, `I2C`, `GPIOLIB`, `CROS_EC`, `IIO_BUFFER`, `IIO_TRIGGERED_BUFFER`, `IIO_KFIFO_BUF`, `REGMAP_I2C`, and `RESET_CONTROLLER`.

## Control Flow
There is no runtime control flow. Build configuration flows from user-selected symbols to dependency checks, helper selections, and Makefile object inclusion.

## Dependencies
Each driver option declares bus or subsystem dependencies. Several buffered drivers select IIO buffer and triggered-buffer support, and Semtech SX drivers share the hidden `SX_COMMON` symbol.

## Integration Points
The symbols defined here are consumed by `drivers/iio/proximity/Makefile` to compile specific objects. Help text names the module produced for each option, making this file the user-visible entry point for enabling these drivers.

## Risks
Missing or incorrect `select` statements can lead to link failures for buffer, regmap, reset, or bus helpers. Symbols and Makefile entries must stay synchronized so each selectable driver produces the expected object.

## Test/Build Signals
Kconfig validation should cover `allyesconfig`, `allmodconfig`, and focused builds for SPI-only, I2C-only, and GPIO-dependent drivers. Compare generated objects with the Makefile to ensure every `obj-$(CONFIG_...)` has a matching config symbol.
