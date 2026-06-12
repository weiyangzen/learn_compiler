# Research: sources/linux/drivers/iio/chemical/Kconfig

## Purpose
This Kconfig menu defines IIO chemical sensor driver options, including gas, VOC, CO2, particulate, humidity, and multi-sensor devices. It also expresses bus-split core/transport relationships for BME680, ENS160, SCD30, SPS30, and similar families.

## Important APIs/data structures
The listed symbols include visible driver choices such as `AOSONG_AGS02MA`, `ATLAS_PH_SENSOR`, `ATLAS_EZO_SENSOR`, `BME680`, `CCS811`, `ENS160`, `IAQCORE`, `MHZ19B`, `PMS7003`, `SCD30_CORE`, `SCD30_I2C`, and `SCD30_SERIAL`, plus additional chemical drivers. Hidden transport symbols such as `BME680_I2C`, `BME680_SPI`, `ENS160_I2C`, and `ENS160_SPI` are selected by their core options.

## Control flow
There is no runtime flow. Kconfig dependencies restrict drivers to available buses and helper subsystems, while `select` clauses pull in regmap, CRC, IIO buffer, triggered-buffer, and transport glue as needed.

## Dependencies
Dependencies include I2C, SPI, SERIAL_DEV_BUS, REGMAP variants, CRC8/CRC16, IIO buffer infrastructure, triggered-buffer support, and IRQ work for Atlas SM sensors.

## Integration points
The menu drives the chemical Makefile and determines which direct drivers, shared cores, and bus wrappers are compiled. It is the build-time contract for sensor drivers in this directory.

## Risks
Core/transport split symbols must stay synchronized or a selected sensor core may lack a usable bus wrapper. Missing helper selects can cause unresolved symbols for triggered buffers, CRC helpers, or regmap operations.

## Test/build signals
Build matrix checks should cover I2C-only, SPI-only, serial-only, and combined I2C/SPI configurations, verifying that selected cores also build their transport modules and required helper infrastructure.
