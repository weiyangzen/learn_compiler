# Research: sources/linux/include/linux/iio/common/st_sensors_spi.h

## Purpose
This header declares the SPI helper entry points for STMicroelectronics IIO sensor drivers.

## Important APIs/Data Structures
It exposes `st_sensors_spi_configure(struct iio_dev *indio_dev, struct spi_device *spi)`.

## Control Flow
SPI-specific drivers call the helper during probe to set bus-specific read/write details on the IIO device and then rely on the shared ST sensor core for chip identification, configuration, and IIO registration.

## Dependencies
It depends on SPI device types and the shared ST sensors core declarations.

## Integration Points
ST sensor SPI variants include this file for common transport setup across accelerometer, gyroscope, magnetometer, and pressure drivers.

## Risks
SPI multi-read bit handling and serial-interface mode configuration must match chip settings. Probe error paths must avoid leaving partially configured SPI state.

## Test/Build Signals
Build ST SPI sensor drivers. Runtime signals include SPI probe, register access, WhoAmI verification, data-ready interrupts, and buffered sampling over SPI.
