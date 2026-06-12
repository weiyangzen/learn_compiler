# Research: sources/linux/drivers/iio/imu/smi330/smi330_spi.c

## Purpose

This file provides the SPI transport wrapper for the Bosch SMI330 core driver. It adapts SMI330 SPI read/write framing into a custom regmap bus and delegates device initialization and IIO registration to the shared core.

## Important APIs/Data Structures

- `smi330_regmap_spi_read()` inserts a pad byte after the register address and uses `spi_write_then_read()`.
- `smi330_regmap_spi_write()` writes the regmap frame directly with `spi_write()`.
- `smi330_regmap_bus` sets `.read_flag_mask = 0x80` for SPI reads.
- `smi330_spi_probe()` creates the regmap and calls `smi330_core_probe()`.
- SPI and OF match tables bind `smi330` / `bosch,smi330`.

## Control Flow

- Probe initializes a regmap using the custom SPI bus and shared SMI330 regmap config.
- The core probe is invoked with the SPI-backed regmap.
- Regmap reads receive a one-byte register buffer, add a second pad byte as required by the SPI protocol, and read the requested values.
- Regmap writes pass through the already packed register/value frame.

## Dependencies

- SPI core and `spi_write_then_read()` / `spi_write()`.
- Shared SMI330 symbols from `smi330_core.c`.
- Regmap custom bus infrastructure.
- Module namespace import `IIO_SMI330`.

## Integration Points

- Binds through `spi_device_id` name `smi330` and OF compatible `bosch,smi330`.
- Uses the same core as I2C, so all IIO behavior, IRQ routing, and buffers are transport-independent.
- The regmap read flag and pad byte are the only SPI-specific protocol details in this file.

## Risks

- The read helper rejects any register size other than one byte; changes to regmap config must keep 8-bit register addresses.
- SPI controllers must preserve the two-byte command phase and read phase expected by the device.
- Passing `&spi->dev` as regmap context makes callbacks recover `struct spi_device` via `to_spi_device()`, so context type must remain consistent with callback assumptions.

## Test/Build Signals

- Build signal: module registration through `module_spi_driver(smi330_spi_driver)`.
- Probe signal: SPI regmap setup should succeed before shared core initialization.
- Protocol signal: reads should show the 0x80 read flag and pad byte behavior on the wire.
- Namespace signal: module must import `IIO_SMI330`.
