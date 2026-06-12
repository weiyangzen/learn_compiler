# Research: sources/linux/drivers/iio/accel/adxl367_spi.c

## Purpose
This file is the SPI transport wrapper for ADXL367. It implements custom SPI command framing for register reads, register writes, and FIFO reads, then delegates shared IIO functionality to the ADXL367 core.

## Important APIs/data structures
`struct adxl367_spi_state` holds the SPI device and prebuilt `spi_message`/`spi_transfer` arrays for register write, register read, and FIFO transfers. It also stores DMA-aligned command buffers. `adxl367_spi_regmap_bus` supplies custom regmap `read` and `write` operations; `adxl367_spi_ops` supplies the FIFO callback.

## Control flow
Probe allocates state, initializes three two-transfer SPI messages for command-plus-payload operations, creates a custom regmap with 8-bit registers and values, and calls `adxl367_probe()`. Register reads send command `0x0B` plus address and receive data in the second transfer. Register writes send command `0x0A` followed by the reg/value payload. FIFO reads send command `0x0D` then receive sample bytes directly into the core's FIFO buffer.

## Dependencies
The file depends on SPI, regmap custom bus support, IIO DMA alignment, module/device matching, and `adxl367.h`. It imports namespace `IIO_ADXL367`.

## Integration points
Device matching is via SPI ID `"adxl367"` and OF compatible `"adi,adxl367"`. The custom regmap bus is used by all core register accesses, while `adxl367_read_fifo()` is used only by the core FIFO drain path.

## Risks
Command framing is hand-built; command byte, address placement, and transfer lengths must remain exact. Reused message/transfer structures are mutated per operation, so concurrent access depends on core/regmap serialization. DMA alignment comments indicate buffer placement matters for some controllers.

## Test/build signals
Build signals include regmap custom bus compatibility and namespace import. Runtime signals are successful SPI regmap init, ID verification by the core, working direct reads/writes, and FIFO capture using the SPI FIFO command.
