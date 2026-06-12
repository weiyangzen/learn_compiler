# Research: sources/linux/drivers/iio/pressure/bmp280-spi.c

## Purpose
This file implements the SPI transport for the Bosch BMP/BME pressure sensor core. It provides SPI-specific regmap bus callbacks, handles BMP3xx-style dummy-read bytes, and delegates device setup to `bmp280_common_probe()`.

## Important APIs/Data Structures
- `bmp280_regmap_spi_write()` clears bit 7 of the register byte for writes and uses `spi_write_then_read()`.
- `bmp280_regmap_spi_read()` performs basic SPI reads.
- `bmp380_regmap_spi_read()` drops the first returned byte required by BMP3xx/BMP5xx SPI reads.
- `bmp280_regmap_bus` and `bmp380_regmap_bus` define regmap bus behavior.
- OF/SPI ID tables map Bosch compatibles to `struct bmp280_chip_info`.

## Control Flow
Probe resolves chip info, chooses the regmap bus based on `chip_info->spi_read_extra_byte`, initializes a device-managed regmap, then calls `bmp280_common_probe()` with the SPI IRQ. All sensor operation is handled by the common core through this regmap.

## Dependencies
- SPI core, regmap, bit helpers, module infrastructure, and `bmp280.h`.
- Imports namespace `IIO_BMP280`.
- The core supplies PM ops used by the SPI driver.

## Integration Points
- Supports BMP085/BMP180/BMP181/BMP280/BME280/BMP380/BMP580 IDs and compatibles on SPI buses.
- SPI bus behavior is hidden behind regmap, so core code remains bus-agnostic.
- Built by `CONFIG_BMP280_SPI`.

## Risks
- Wrong `spi_read_extra_byte` selection corrupts register reads for BMP3xx/BMP5xx devices.
- The write helper assumes two-byte regmap writes and copies only two bytes.
- `bmp380_regmap_spi_read()` rejects reads larger than `BME280_BURST_READ_BYTES`; future larger burst reads need transport changes.

## Test/Build Signals
- Build requires `CONFIG_BMP280_SPI` and `SPI_MASTER`.
- Runtime validation should cover register ID reads, multi-byte burst reads, and writes on both old and dummy-byte SPI protocols.
- Link success validates common-core namespace imports.
