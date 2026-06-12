# Research: sources/linux/drivers/iio/light/st_uvis25_spi.c

## Purpose
This file is the SPI transport front end for the ST UVIS25 UV sensor. It builds the SPI regmap with read and auto-increment command bits, then delegates device initialization and IIO behavior to the shared UVIS25 core.

## Important APIs/data structures
`st_uvis25_spi_regmap_config` sets 8-bit register/value access, `read_flag_mask` to `UVIS25_SENSORS_SPI_READ | UVIS25_SPI_AUTO_INCREMENT`, and `write_flag_mask` to `UVIS25_SPI_AUTO_INCREMENT`. `st_uvis25_spi_probe()` initializes the regmap with `devm_regmap_init_spi()` and calls `st_uvis25_probe()`.

## Control flow
SPI probe creates the regmap, logs/returns regmap initialization failures, then forwards the SPI device, IRQ, and regmap to the core. Registration, buffering, direct reads, and PM are all handled by the shared core after that handoff.

## Dependencies
The file depends on SPI, regmap, module/mod_devicetable support, and `st_uvis25.h`. It requires the core's exported `st_uvis25_probe()` and PM ops from namespace `IIO_UVIS25`.

## Integration points
It binds through OF compatible `st,uvis25` and SPI id `uvis25`. The SPI driver is named `st_uvis25_spi`, attaches `st_uvis25_pm_ops`, and imports the core namespace.

## Risks
SPI command-bit encoding is the main transport-specific risk: missing the read bit or auto-increment bit would break register access expected by the core. The shared compatible string means board descriptions must select the correct bus node.

## Test/build signals
Build signals include `module_spi_driver(st_uvis25_driver)`, OF and SPI device tables, `MODULE_IMPORT_NS("IIO_UVIS25")`, and GPL v2 metadata. Runtime tests should confirm SPI regmap reads WHOAMI through the core, IRQ forwarding works, and PM ops resolve.
