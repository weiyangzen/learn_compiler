# Research: sources/linux/drivers/iio/accel/kionix-kx022a-spi.c

## Purpose

This file is the SPI transport wrapper for the ROHM/Kionix KX022A-family accelerometer core. It provides SPI binding, chip metadata lookup, regmap initialization, and delegation to the shared core.

## Important APIs/Data Structures

`kx022a_spi_probe()` obtains `struct kx022a_chip_info` using `spi_get_device_match_data()`, initializes a SPI regmap using `chip_info->regmap_config`, and calls `kx022a_probe_internal()`. SPI ID and OF tables bind KX022A, KX132-1211, KX134-1211, KX132ACR-LBZ, and KX134ACR-LBZ.

## Control Flow

Probe rejects devices without `spi->irq`, resolves chip info, initializes regmap, and delegates to the core. The SPI driver uses asynchronous probe preference and relies on devm cleanup in the core.

## Dependencies

The wrapper depends on Linux SPI, IRQ metadata, regmap SPI support, and the exported `IIO_KX022A` namespace. It also depends on each chip-info object providing a regmap config appropriate for SPI access.

## Integration Points

It registers as `kx022a-spi`. The shared core owns regulator enablement, WHO_AM_I checks, reset, trigger setup, threaded IRQ, FIFO, and IIO registration.

## Risks

Probe requires an IRQ. If future hardware supports polling-only use, this wrapper would need changes. Match data and SPI ID `driver_data` must stay synchronized with exported core chip-info structures. SPI framing relies entirely on regmap defaults from the chip config.

## Test/Build Signals

Build with SPI and KX022A core support. Runtime checks include IRQ requirement handling, regmap creation, chip detection, raw reads, data-ready triggered buffer capture, hardware FIFO watermark flush, and clean devm-managed remove.
