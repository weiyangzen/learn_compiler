# Research: sources/linux/drivers/iio/gyro/st_gyro_spi.c

## Purpose
This file provides the SPI transport wrapper for STMicroelectronics three-axis gyroscopes supported by the shared ST gyro core.

## Important APIs/Data Structures
- OF match table maps ST gyro compatible strings to device names.
- `st_gyro_spi_probe()` allocates the IIO device, resolves core settings, configures SPI transfer functions, and calls `st_gyro_common_probe()`.
- SPI ID table lists supported module/device names.
- The driver imports namespace `IIO_ST_SENSORS`.

## Control Flow
Probe resolves settings from firmware or SPI ID, allocates IIO state, initializes ST sensor data for SPI communication, and delegates the rest of setup to the common core. Registration is handled by `module_spi_driver()`.

## Dependencies
The wrapper depends on SPI master support, IIO core, ST sensors SPI common helpers, and the ST gyro core exports.

## Integration Points
Kconfig `IIO_ST_GYRO_SPI_3AXIS` selects this wrapper and `IIO_ST_SENSORS_SPI`. It shares core settings, PM behavior, and IIO channel definitions with the I2C wrapper.

## Risks
Device-name and compatible matching must stay synchronized with the shared settings table. SPI transfer-function setup must correctly reflect ST common SPI register semantics.

## Test/Build Signals
Build with `CONFIG_IIO_ST_GYRO_SPI_3AXIS`. Runtime signals include OF/SPI matching, successful ST SPI transfer initialization, common probe success, and readable IIO gyro attributes.
