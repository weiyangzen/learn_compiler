# Research: sources/linux/drivers/iio/pressure/st_pressure_spi.c

## Purpose
This file is the SPI transport wrapper for STMicroelectronics pressure sensors and delegates common behavior to the ST pressure core.

## Important APIs/Data Structures
The OF and SPI id tables list supported pressure sensor names, including legacy `-press` aliases for older single-chip devices. `st_press_spi_probe()` uses `st_sensors_dev_name_probe()`, `st_press_get_settings()`, `st_sensors_spi_configure()`, `st_sensors_power_enable()`, and `st_press_common_probe()`.

## Control Flow
Probe normalizes `spi->modalias`, looks up settings, allocates IIO state, configures SPI access through ST common helpers, enables sensor power, and calls the common pressure probe for id verification, channels, buffers, triggers, and IIO registration.

## Dependencies
The wrapper depends on SPI, IIO, the ST common sensor framework, ST SPI configuration helpers, module tables, and `st_pressure.h`.

## Integration Points
It matches the same ST pressure variants as the I2C wrapper through OF compatible strings and SPI ids. `st_pressure_core.c` supplies the device-specific register tables and IIO ABI.

## Risks
String-based modalias normalization is a central failure point. SPI settings such as 3-wire mode and multi-read behavior are encoded in the sensor settings table rather than in this wrapper, so incorrect settings affect all SPI access.

## Test/Build Signals
Build with SPI and the ST sensors common framework. Runtime validation should cover probe, WAI verification, raw pressure/temp reads, ODR writes, and triggered buffers for an IRQ-capable SPI board.

