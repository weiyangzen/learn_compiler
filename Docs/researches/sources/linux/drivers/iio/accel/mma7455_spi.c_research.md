# Research: sources/linux/drivers/iio/accel/mma7455_spi.c

## Purpose
This file is the SPI bus wrapper for the MMA7455/MMA7456 accelerometer core. It performs SPI regmap setup and delegates all sensor behavior to `mma7455_core.c`.

## Important APIs/Data Structures
The wrapper defines `mma7455_spi_probe()` and `mma7455_spi_remove()`, uses `devm_regmap_init_spi()`, and forwards to `mma7455_core_probe()`/`mma7455_core_remove()`. Supported SPI IDs are `mma7455` and `mma7456`.

## Control Flow
On probe, the driver obtains the SPI device ID, initializes a regmap using the shared `mma7455_core_regmap`, and calls the core probe with the SPI device name. On removal, it calls the core remove function. Registration uses `module_spi_driver()`.

## Dependencies
The file depends on Linux SPI, regmap, module infrastructure, and `mma7455.h`. It has no local IIO logic.

## Integration Points
The wrapper imports namespace `IIO_MMA7455` and binds by SPI modalias IDs. It shares the same core and userspace ABI as the I2C wrapper.

## Risks
The probe path assumes `spi_get_device_id(spi)` returns a valid ID before dereferencing `id->name`. No OF table is declared here, so firmware-based SPI matching would need to be supplied elsewhere or added.

## Test/Build Signals
Build signals include `MODULE_DEVICE_TABLE(spi)`, namespace import, and `module_spi_driver()`. Runtime validation should cover SPI regmap setup, WHOAMI validation in the core, and cleanup through the remove path.
