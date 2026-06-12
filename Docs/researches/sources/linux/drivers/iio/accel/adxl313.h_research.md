# Research: sources/linux/drivers/iio/accel/adxl313.h

## Purpose
`adxl313.h` is the shared interface between the ADXL312/ADXL313/ADXL314 IIO core driver and its I2C/SPI transport frontends. It centralizes register definitions, device IDs, bit masks, FIFO constants, exported regmap access tables, chip metadata, private state layout, and the core probe prototype.

## Important APIs/Data Structures
- Register macros cover identity, reset, offset, activity/inactivity, bandwidth, power, interrupt, data, and FIFO registers.
- Bit masks define rate, power-control, range/full-resolution, SPI/I2C mode, interrupt status, and FIFO fields.
- `enum adxl313_device_type` distinguishes `ADXL312`, `ADXL313`, and `ADXL314`.
- `struct adxl313_data` stores the regmap, chip info, transfer lock, watermark, direct-transfer buffer, and FIFO buffer.
- `struct adxl313_chip_info` describes per-chip name, type, scale factor, variable range support, reset support, and identity-check callback.
- Export declarations expose readable/writable regmap tables, volatility check, chip info table, and `adxl313_core_probe()`.

## Control Flow
Bus frontends include this header to choose a regmap config and pass matched `adxl313_chip_info` to `adxl313_core_probe()`. The core includes it to implement the exported access tables and chip info, then uses the register constants and masks in setup, raw reads/writes, event control, FIFO handling, and interrupt handling.

## Dependencies
- IIO core types from `<linux/iio/iio.h>`.
- Regmap types used by declarations and bus frontends.
- The ADXL313 core implementation provides the exported symbols declared here.

## Integration Points
- Used directly by `adxl313_core.c`, `adxl313_i2c.c`, and `adxl313_spi.c`.
- Defines the core/frontend ABI for namespace `IIO_ADXL313`.
- Aligns Kconfig split modules so bus drivers can reuse common IIO behavior.

## Risks
- Register constants and masks are shared across all chip variants; incorrect variant assumptions can break one transport or chip family.
- `struct adxl313_data` embeds DMA-aligned buffers, so layout changes must preserve IIO buffer alignment.
- The `chip_info` callbacks and variant flags drive setup behavior; wrong match data can skip required reset or range setup.

## Test/Build Signals
- Header consumers should compile for I2C and SPI frontends with no duplicate definitions.
- Namespace exports from the core must satisfy bus driver imports.
- Variant probing should select the expected `adxl31x_chip_info[]` entry for ADXL312, ADXL313, and ADXL314.
