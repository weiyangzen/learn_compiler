# Research: sources/linux/drivers/iio/common/ssp_sensors/Kconfig

## Purpose
This Kconfig file defines Samsung SSP sensorhub and common IIO support options.

## Important APIs/Data Structures
The options are `IIO_SSP_SENSORHUB`, a SPI-dependent Samsung sensorhub driver selecting `MFD_CORE`, and `IIO_SSP_SENSORS_COMMONS`, which depends on the sensorhub and selects IIO buffer/kfifo support.

## Control Flow
Kconfig presents an "SSP Sensor Common" menu. The sensorhub option builds the SPI/MFD hub driver; the commons option builds shared IIO helpers for SSP sensors.

## Dependencies
It depends on SPI for the hub and IIO buffering for commons. Concrete SSP IIO sensor drivers depend on these symbols outside this file.

## Integration Points
The adjacent Makefile maps the hub to `sensorhub.o` and commons to `ssp_iio.o`. The local `ssp.h` header defines private hub structures and command constants used by those objects.

## Risks
The commons option depends on the hub, so helper-only builds are not supported. Incorrect dependency selection could expose sensor IIO code without the SPI hub.

## Test/Build Signals
Build with each option enabled as built-in and module. Confirm `sensorhub` and `ssp_iio` objects link and that dependent SSP IIO drivers can select/use the commons option.
