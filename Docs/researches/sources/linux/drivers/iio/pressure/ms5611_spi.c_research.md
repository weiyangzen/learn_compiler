# Research: sources/linux/drivers/iio/pressure/ms5611_spi.c

## Purpose
This file implements SPI access for MS5611/MS5607 sensors and connects it to the shared MS5611 IIO core.

## Important APIs/Data Structures
SPI callbacks include `ms5611_spi_reset()`, `ms5611_spi_read_prom_word()`, `ms5611_spi_read_adc()`, and `ms5611_spi_read_adc_temp_and_pressure()`. Probe configures `spi->mode = SPI_MODE_0` and caps speed to 20 MHz before filling `struct ms5611_state`.

## Control Flow
Probe allocates the IIO state, stores driver data, configures SPI mode/speed, assigns callbacks, and calls `ms5611_probe()`. Measurement flow writes a conversion command, waits according to selected OSR, reads a 24-bit ADC value, and repeats for pressure.

## Dependencies
The file depends on SPI APIs, unaligned big-endian helpers, module tables, delay APIs, and `ms5611.h`.

## Integration Points
It supports SPI ids and OF compatibles for `meas,ms5611` and `meas,ms5607`, importing namespace `IIO_MS5611`. The shared core owns PROM validation, compensation, IIO channels, and buffering.

## Risks
The source explicitly requires `&osr->cmd` to be aligned because it is passed as a `void *` SPI buffer. Any future structure packing change can break this. Device tree SPI settings are overridden for mode and max speed, which is intentional but should be considered during board bring-up.

## Test/Build Signals
Build with SPI and the common MS5611 core. Runtime tests should verify SPI setup, PROM CRC, processed samples, all oversampling settings, and both sensor variants.

