# Research: sources/linux/drivers/iio/pressure/hsc030pa_spi.c

## Purpose
This file is the SPI transport wrapper for Honeywell HSC/SSC pressure and temperature sensors. It exposes a simple SPI read callback to the shared `hsc030pa` core and registers SPI/OF matching.

## Important APIs/Data Structures
`hsc_spi_recv()` obtains the `struct spi_device` from `struct hsc_data::dev`, waits for the sensor response window, and reads `HSC_REG_MEASUREMENT_RD_SIZE` bytes into `data->buffer` with `spi_read()`. `hsc_spi_probe()` passes that callback into `hsc_common_probe()`.

## Control Flow
The module driver binds through SPI ids or OF compatible strings. Probe immediately delegates shared IIO setup to the core. Each measurement path sleeps for `HSC_RESP_TIME_MS`, reads a fixed-size payload, and relies on the core for decoding and IIO exposure.

## Dependencies
The wrapper depends on `hsc030pa.h`, SPI core APIs, delay APIs, module tables, and IIO headers. It imports the `IIO_HONEYWELL_HSC030PA` namespace for the common probe symbol.

## Integration Points
It matches `honeywell,hsc030pa` and `hsc030pa`, sharing the same user-visible device name as the I2C transport. Integration with the common core occurs through the `hsc_common_probe()` transport callback contract.

## Risks
The transport does not set or validate SPI mode, word size, or speed, so board description and controller defaults must match the sensor. Interrupted response sleeps are ignored as in the I2C wrapper.

## Test/Build Signals
Build with SPI and the Honeywell HSC SPI module enabled. Runtime smoke tests should confirm probe, fixed-length `spi_read()` success, and valid IIO readings from the shared pressure/temperature channels.

