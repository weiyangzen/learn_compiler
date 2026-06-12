# Research: sources/linux/drivers/iio/accel/kionix-kx022a-i2c.c

## Purpose

This file is the I2C transport wrapper for the ROHM/Kionix KX022A-family accelerometer core. It validates that an IRQ is configured, initializes an I2C regmap from chip-specific metadata, and calls the shared probe routine.

## Important APIs/Data Structures

`kx022a_i2c_probe()` obtains `struct kx022a_chip_info` via `i2c_get_match_data()`. The I2C ID and OF tables map KX022A, KX132-1211, KX134-1211, KX132ACR-LBZ, and KX134ACR-LBZ to exported chip-info structures from the core.

## Control Flow

Probe rejects devices without `i2c->irq`, obtains chip info, creates a regmap with the chip's `regmap_config`, and calls `kx022a_probe_internal()`. The shared core then retrieves the regmap from the device, verifies WHO_AM_I, configures IRQ/trigger/FIFO, and registers IIO.

## Dependencies

The wrapper depends on Linux I2C, IRQ metadata, regmap I2C support, and namespace `IIO_KX022A`. It assumes the core chip-info objects are exported and match the bus tables.

## Integration Points

The registered driver name is `kx022a-i2c`, with asynchronous probe preference. All IIO behavior and lifecycle are devm-managed by the core.

## Risks

The driver requires an IRQ even for direct raw reads because the core is designed around interrupt-backed trigger/FIFO support. If board firmware omits IRQ data, probe fails. Match data must be available for both I2C ID and OF binding paths.

## Test/Build Signals

Build with I2C and the KX022A core. Runtime checks include IRQ discovery, I2C regmap creation, chip-info selection for each supported variant, WHO_AM_I warning behavior, raw reads, data-ready trigger, FIFO watermark capture, and remove cleanup through devm.
