# Research: sources/linux/drivers/iio/magnetometer/st_magn_spi.c

## Purpose
Provides the SPI transport binding for ST magnetometers supported by the shared ST magnetometer core.

## Important APIs/Data Structures
`st_magn_of_match[]` lists SPI-capable compatibles and maps them to device-name strings. `st_magn_id_table[]` is the SPI modalias table. `st_magn_spi_probe()` builds the common `st_sensor_data` state.

## Control Flow
Probe normalizes `spi->modalias`, looks up shared settings, allocates an IIO device, assigns the settings, configures SPI communication with `st_sensors_spi_configure()`, enables sensor power, and calls `st_magn_common_probe()`.

## Dependencies
Depends on SPI, IIO core, ST common sensor helpers, ST SPI transport helpers, and `st_magn.h`.

## Integration Points
Registers as `"st-magn-spi"` and imports namespace `IIO_ST_SENSORS`. Common behavior, channels, sysfs, and buffering are supplied by `st_magn_core.c`.

## Risks
Only a subset of shared ST magnetometer names appears in the SPI table. Adding a new chip requires aligning OF compatible, SPI ID, header name, and core settings.

## Test/Build Signals
Build should resolve ST SPI helper symbols. Runtime testing should cover modalias/OF matching, SPI register access, common WAI verification, and raw XYZ reads.
