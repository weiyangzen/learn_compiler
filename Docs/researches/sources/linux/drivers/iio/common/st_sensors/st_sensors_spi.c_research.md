# Research: sources/linux/drivers/iio/common/st_sensors/st_sensors_spi.c

## Purpose
Provides the common SPI setup helper for ST IIO sensor drivers, including optional 3-wire SPI configuration and regmap initialization.

## Important APIs/Data Structures
- `st_sensors_spi_configure()` initializes SPI regmap, stores the IIO device as driver data, sets the IIO name, and records IRQ.
- `st_sensors_is_spi_3_wire()` checks firmware property `spi-3wire` and platform data.
- `st_sensors_configure_spi_3_wire()` writes the sensor-specific SIM register when 3-wire mode is needed.
- Regmap configs differ by use of multi-read flag `0xc0`.

## Control Flow
Configuration checks for 3-wire mode and writes the SIM setting if supported, selects a regmap config based on `multi_read_bit`, initializes `devm_regmap_init_spi()`, stores the IIO device in SPI driver data, assigns `spi->modalias` as IIO name, and stores `spi->irq`.

## Dependencies
Depends on SPI, device properties, regmap SPI backend, IIO core, and ST public SPI/common sensor headers.

## Integration Points
Concrete ST SPI sensor drivers call this before using ST core helpers. The helper supplies `sdata->regmap` for all later register operations and carries bus IRQ information into trigger allocation.

## Risks
3-wire configuration silently does nothing when the sensor settings lack a SIM register, so platform configuration must match hardware capability. Wrong multi-read flag configuration can break burst reads used by buffered sampling.

## Test/Build Signals
Build signal is export of `st_sensors_spi_configure` under `IIO_ST_SENSORS` and Kconfig selection of `REGMAP_SPI`. Runtime signals are successful regmap setup, optional 3-wire write success, and correct device data/name/IRQ setup.
