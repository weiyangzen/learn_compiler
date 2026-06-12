# Research: sources/linux/drivers/iio/dac/ad5446-spi.c

## Purpose
Provides the SPI bus frontend for the shared AD5446-family single-channel DAC core across many ADI and compatible TI devices.

## Important APIs/Data Structures
- `ad5446_write()` sends a 16-bit big-endian command.
- `ad5660_write()` sends a 24-bit big-endian command for devices requiring 24-bit transfers.
- Per-device `struct ad5446_chip_info` entries define channel resolution, storage, shift, optional internal reference, and write function.
- SPI and OF tables map many compatible part names to chip-info entries.

## Control Flow
Probe fetches match data from the SPI device, validates it, and delegates to `ad5446_probe()` in the core. The shared core later calls the chip-specific write callback for raw writes and powerdown transitions.

## Dependencies
Depends on SPI, OF/mod device tables, unaligned big-endian helpers, and the shared AD5446 core header. Imports `IIO_AD5446`.

## Integration Points
Builds as `ad5446-spi` under `CONFIG_AD5446_SPI`, selecting the shared AD5446 core. The frontend supplies transport formatting and device compatibility coverage while `ad5446.c` supplies IIO behavior.

## Risks
Many compatible strings alias to similar chip-info entries; incorrect aliasing would expose wrong resolution, shift, or transfer width. Internal-reference variants rely on chip-info `int_vref_mv` when no `vcc` regulator is present.

## Test/Build Signals
Build requires SPI and the AD5446 core. Runtime signals include match-data selection, common probe success, and correct 16-bit or 24-bit SPI writes for the matched part.
