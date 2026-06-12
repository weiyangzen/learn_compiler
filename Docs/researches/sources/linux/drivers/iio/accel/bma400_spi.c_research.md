# Research: sources/linux/drivers/iio/accel/bma400_spi.c

## Purpose
This is the SPI transport wrapper for Bosch BMA400. It implements a custom regmap bus to handle the device's dummy-byte SPI read behavior and delegates shared IIO logic to the BMA400 core.

## Important APIs/data structures
`bma400_regmap_bus` supplies custom `read` and `write` operations, `BIT(7)` read flag, and `max_raw_read` of two bytes. `bma400_regmap_spi_read()` performs `spi_write_then_read()` and drops the first returned byte. `bma400_spi_probe()` creates the custom regmap and calls `bma400_probe()`.

## Control flow
Probe initializes a custom regmap using the SPI device as context, performs an initial chip-ID read because the first SPI read may return garbage, then calls the shared core probe with `spi->irq` and device ID name. Reads reject requests larger than two data bytes, read one extra dummy byte, and copy data after the dummy byte.

## Dependencies
The file depends on SPI, custom regmap bus support, module/device tables, and `bma400.h`. It imports namespace `IIO_BMA400`.

## Integration points
It matches SPI ID `"bma400"` and OF compatible `"bosch,bma400"`. The core uses this regmap for all register access, including multi-byte reads constrained by `max_raw_read`.

## Risks
The two-byte maximum raw read must cover all core regmap operations on SPI; larger bulk reads would fail with `-EINVAL`. The first-read workaround is advisory and errors are logged but do not stop core probe. Dummy-byte handling must remain correct or every read is shifted.

## Test/build signals
Build signals include custom regmap bus compilation and namespace import. Runtime signals are initial chip-ID read behavior, successful core probe, valid raw/temp/status reads through dummy-byte handling, and IRQ-triggered buffer/event operation.
