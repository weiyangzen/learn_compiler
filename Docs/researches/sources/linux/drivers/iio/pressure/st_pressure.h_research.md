# Research: sources/linux/drivers/iio/pressure/st_pressure.h

## Purpose
This header defines shared constants, sensor names, platform defaults, and buffer hooks for the STMicroelectronics pressure sensor driver family.

## Important APIs/Data Structures
`enum st_press_type` enumerates supported ST pressure sensors. Device-name macros identify LPS001WP, LPS25H, LPS331AP, LPS22HB, LPS33HW, LPS35HW, LPS22HH, and LPS22DF variants. `default_press_pdata` defaults data-ready to INT1. Buffer helpers are declared or stubbed depending on `CONFIG_IIO_BUFFER`.

## Control Flow
There is no direct runtime control flow. The header controls which buffer support functions are visible and supplies the common names used by I2C/SPI matching and core settings lookup.

## Dependencies
It depends on Linux types and the shared ST sensors common header. Buffer declarations depend on `CONFIG_IIO_BUFFER`.

## Integration Points
`st_pressure_core.c` uses names and default platform data. `st_pressure_i2c.c` and `st_pressure_spi.c` use the names and type enum in match tables. `st_pressure_buffer.c` implements the declared buffer helpers when buffering is enabled.

## Risks
Name consistency is critical because settings lookup is string-based. The `default_press_pdata` is marked `__maybe_unused`, but when no platform data is provided it can silently select INT1 for devices with data-ready capability.

## Test/Build Signals
Build both with and without `CONFIG_IIO_BUFFER` to verify declarations and stubs. Transport builds validate all device-name macros and enum values used by id tables.

