# Research: sources/linux/drivers/iio/dac/ad5686-spi.c

## Purpose
This file is the SPI bus wrapper for the AD5686-family shared DAC core. It implements family-specific SPI frame encoding and readback for multiple register map variants, then delegates IIO registration and chip metadata to `ad5686.c`.

## Important APIs/Data Structures
`ad5686_spi_write()` implements write framing for `AD5310_REGMAP`, `AD5683_REGMAP`, and `AD5686_REGMAP`. `ad5686_spi_read()` performs two-transfer readback for supported SPI register maps. The wrapper passes these functions to `ad5686_probe()` along with `enum ad5686_supported_device_ids` selected from the SPI ID table.

## Control Flow
On probe, `ad5686_spi_probe()` reads the SPI ID and calls the common probe. Writes encode either 16-bit or 24-bit command frames depending on the selected regmap. Reads first send a readback-enable command with `cs_change`, then send a NOOP while receiving the result.

## Dependencies
It depends on SPI, module support, and the shared `ad5686.h` definitions. It imports namespace `IIO_AD5686`.

## Integration Points
SPI IDs include AD5310R, AD5672R/74R/76/76R/79R, AD5681R/82R/83/83R/84/84R/85R/86/86R, plus an `ad5685` compatibility alias mapped to AD5685R. The common core supplies IIO raw, scale, reference, and powerdown sysfs behavior.

## Risks
`AD5310_REGMAP` readback returns `-ENOTSUPP`, so common raw reads can fail for those devices. The 24-bit protocols transmit from `d8[1]`, relying on big-endian 32-bit staging alignment. The SPI ID table only covers SPI-capable variants; adding I2C-only devices here would use the wrong transport.

## Test/Build Signals
Build should confirm the wrapper links to `ad5686_probe()` and imports `IIO_AD5686`. Runtime coverage should include probe for each regmap type, raw write framing, readback on AD5683/AD5686 maps, expected read failure on AD5310 if raw reads are attempted, and powerdown operations routed through common code.
