# Research: sources/linux/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_spi.c

## Purpose

This file implements the SPI transport wrapper for the ST LSM9DS0/LSM303D IMU core. It resolves the modalias/device name, creates an SPI regmap, fills shared wrapper state, and calls the common LSM9DS0 probe.

## Important APIs/Data Structures

- `st_lsm9ds0_of_match[]` and `st_lsm9ds0_id_table[]` bind OF compatibles and SPI modalias names.
- `st_lsm9ds0_regmap_config` uses 8-bit registers/values and `.read_flag_mask = 0xc0` for SPI reads.
- `st_lsm9ds0_spi_probe()` normalizes `spi->modalias`, allocates `struct st_lsm9ds0`, initializes regmap, stores driver data, and calls `st_lsm9ds0_probe()`.

## Control Flow

- Probe runs `st_sensors_dev_name_probe()` against the SPI modalias.
- Wrapper state is allocated and populated with parent device, selected name, and IRQ.
- SPI regmap is initialized through `devm_regmap_init_spi()`.
- The shared core creates accelerometer and magnetometer IIO devices using common ST sensor libraries.

## Dependencies

- SPI core and regmap-SPI backend.
- Common ST sensor SPI helper for name probing.
- Shared LSM9DS0 core and common ST accelerometer/magnetometer libraries.
- OF modalias matching.

## Integration Points

- Binds to `st,lsm303d-imu`, `st,lsm9ds0-imu`, and matching SPI IDs.
- Passes a shared SPI-backed regmap to both logical sensors through the core.
- Uses `spi_set_drvdata()` for access to wrapper state by the device core.

## Risks

- The SPI read flag mask differs from I2C (`0xc0` vs `0x80`), so bus-specific regmap config must not be shared accidentally.
- Name normalization mutates `spi->modalias`; the resulting name must match common ST settings.
- Regmap initialization failures are returned without additional error context.

## Test/Build Signals

- Build signal: module registration through `module_spi_driver(st_lsm9ds0_driver)`.
- Probe signal: SPI regmap setup followed by core probe should register accelerometer and magnetometer IIO devices.
- Match signal: OF and SPI ID names should be recognized by common ST settings.
- Namespace signal: module imports `IIO_ST_SENSORS`.
