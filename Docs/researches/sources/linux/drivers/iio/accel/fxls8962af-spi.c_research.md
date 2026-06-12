# Research: sources/linux/drivers/iio/accel/fxls8962af-spi.c

## Purpose

This file is the SPI transport wrapper for the NXP FXLS8962AF-family accelerometer core. It creates a SPI regmap and delegates sensor setup and IIO registration to `fxls8962af-core.c`.

## Important APIs/Data Structures

`fxls8962af_probe()` initializes `fxls8962af_spi_regmap_conf` with `devm_regmap_init_spi()` and calls `fxls8962af_core_probe()`. `fxls8962af_spi_of_match[]` and `fxls8962af_spi_id_table[]` bind FXLS8962AF and FXLS8964AF over SPI.

## Control Flow

Probe checks for regmap initialization errors and passes device, regmap, and IRQ into the core. The SPI driver uses the shared PM ops and has no separate remove path because the core relies on devm-managed cleanup.

## Dependencies

The wrapper depends on Linux SPI, regmap SPI support, module matching, and the `IIO_FXLS8962AF` namespace. It also depends on the core's SPI regmap configuration, which uses pad bits suitable for this device family.

## Integration Points

It registers as `fxls8962af_spi`. All IIO channels, threshold events, FIFO handling, wakeup setup, regulators, and PM behavior are implemented by the core.

## Risks

Only FXLS8962AF and FXLS8964AF are listed for SPI matching, while the core has additional chip entries. If newer variants are valid over SPI, match tables need updates. SPI transfer framing is encoded in the shared regmap config; incorrect pad-bit assumptions would affect all register access.

## Test/Build Signals

Build with SPI and the FXLS8962AF core. Runtime checks include SPI regmap setup, WHO_AM_I detection, raw accel/temp reads, scale and ODR writes, IRQ FIFO flushes, threshold events, and PM suspend/resume.
