# Research: sources/linux/drivers/iio/accel/adxl380.h

## Purpose
This header defines the shared ADXL380-family core interface and chip metadata used by the I2C and SPI transport wrappers.

## Important APIs/data structures
`enum adxl380_odr` names the four ODR modes used by the core. `struct adxl380_chip_info` contains variant name, scale table, sample-frequency table, IIO info pointer, temperature offset, chip ID, and low-power capability. The header declares chip-info exports for ADXL318, ADXL319, ADXL380, and ADXL382 plus `adxl380_probe()` and `adxl380_readable_noinc_reg()`.

## Control flow
The header has no runtime flow. Bus drivers select a chip-info pointer from match data, create a regmap, and call `adxl380_probe()`. Their regmap configs call `adxl380_readable_noinc_reg()` to allow FIFO no-increment reads.

## Dependencies
The header includes Linux regmap declarations and bit types indirectly through included users. It references `struct iio_info` in chip info, so including C files must provide IIO type visibility before use in practice.

## Integration points
The transport wrappers are the direct consumers. The core exports chip-info objects and probe/readable helpers in namespace `IIO_ADXL380`, which bus modules import.

## Risks
Incorrect chip-info data changes user-visible scale, ODR, temperature offset, event support, and low-power behavior. A mismatch between readable-noinc declaration and regmap configs would break FIFO draining.

## Test/build signals
Build success verifies the shared declarations align across core and wrappers. Runtime signals are correct variant selection from I2C/SPI IDs and expected IIO attributes for ADXL318/319 versus ADXL380/382.
