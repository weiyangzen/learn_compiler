# Research: sources/linux/drivers/iio/pressure/bmp280-i2c.c

## Purpose
This file implements the I2C transport for the Bosch BMP/BME pressure sensor core. It selects chip metadata from firmware/device IDs, creates an I2C regmap, and delegates all sensor behavior to `bmp280_common_probe()`.

## Important APIs/Data Structures
- `bmp280_i2c_probe()` obtains `struct bmp280_chip_info`, initializes `devm_regmap_init_i2c()`, and calls the common probe.
- OF match table maps Bosch compatibles to chip descriptors for BMP085, BMP180, BMP280, BME280, BMP380, and BMP580.
- I2C ID table mirrors those variants and stores chip descriptor pointers.

## Control Flow
On probe, the driver resolves chip info using I2C match data, creates a regmap using the chip descriptor's `regmap_config`, then passes the device, regmap, chip info, I2C ID name, and optional IRQ to the core. All direct reads, buffering, PM, and IRQ behavior are handled by the core after that.

## Dependencies
- I2C core, regmap I2C, module infrastructure, and `bmp280.h`.
- Imports namespace `IIO_BMP280` for common probe, PM ops, and chip descriptors.
- Kconfig selects this hidden symbol when `BMP280` and `I2C` are enabled.

## Integration Points
- The driver name is `bmp280`, while supported compatibles cover multiple Bosch generations.
- Shares `bmp280_dev_pm_ops` from the common core.
- Passes client IRQ to the common core for optional data-ready/EOC handling.

## Risks
- `i2c_get_match_data()` must return a valid chip descriptor; malformed board data can lead to bad regmap setup.
- The probe uses `id->name`, so enumeration without a valid I2C ID would be unsafe.
- Transport only reports regmap allocation failure; chip-level mismatch diagnostics come later from the core.

## Test/Build Signals
- Build requires `CONFIG_BMP280_I2C`, `I2C`, and `REGMAP_I2C`.
- Probe testing should cover each compatible mapping and an IRQ/no-IRQ configuration.
- Module link success validates the `IIO_BMP280` namespace import.
