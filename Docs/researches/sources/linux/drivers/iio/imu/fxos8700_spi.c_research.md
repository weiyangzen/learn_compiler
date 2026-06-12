# Research: sources/linux/drivers/iio/imu/fxos8700_spi.c

## Purpose
This file provides the SPI transport wrapper for the NXP FXOS8700 accelerometer/magnetometer driver.

## Important APIs/Data Structures
- `fxos8700_spi_probe()` initializes a SPI regmap with `fxos8700_regmap_config` and calls `fxos8700_core_probe()`.
- SPI device ID table matches `"fxos8700"`.
- ACPI match table uses `"FXOS8700"`.
- Device-tree match table uses compatible `"nxp,fxos8700"`.
- `fxos8700_spi_driver` is registered by `module_spi_driver()`.

## Control Flow
The SPI probe creates a devm-managed SPI regmap, retrieves the SPI device ID for the IIO name, and delegates common initialization to the core with `use_spi=true`.

## Dependencies
- Depends on Linux SPI, regmap-SPI, module and device-table helpers, and `fxos8700.h`.

## Integration Points
- Binds via SPI modalias, ACPI, or device tree.
- Shares all runtime behavior with `fxos8700_core.c`.

## Risks
- `spi_get_device_id(spi)` is dereferenced unconditionally for `id->name`; this assumes a matching SPI ID entry exists for all bound devices.
- The shared regmap config does not define SPI-specific read/write flags in this file, so correct SPI access depends on regmap defaults and controller/device setup.

## Test/Build Signals
- Build with the FXOS8700 SPI module enabled.
- Runtime signals include successful SPI regmap creation, core chip-ID validation, and direct raw/scale/ODR IIO attributes on SPI-attached hardware.
