# Research: sources/linux/drivers/iio/imu/fxos8700_i2c.c

## Purpose
This file provides the I2C transport wrapper for the NXP FXOS8700 accelerometer/magnetometer driver.

## Important APIs/Data Structures
- `fxos8700_i2c_probe()` initializes an I2C regmap with `fxos8700_regmap_config` and calls `fxos8700_core_probe()`.
- I2C device ID table matches `"fxos8700"`.
- ACPI match table uses `"FXOS8700"`.
- Device-tree match table uses compatible `"nxp,fxos8700"`.
- `fxos8700_i2c_driver` is registered by `module_i2c_driver()`.

## Control Flow
The probe callback creates a devm-managed I2C regmap, derives the IIO device name from the I2C ID when present, and delegates all sensor initialization and IIO registration to the shared core with `use_spi=false`.

## Dependencies
- Depends on Linux I2C, regmap-I2C, module and device-table helpers, and `fxos8700.h`.

## Integration Points
- Binds via I2C modalias, ACPI, or device tree.
- Supplies the common core with the transport regmap and optional device name.

## Risks
- If `i2c_client_get_device_id()` returns NULL for firmware-only matched devices, the core falls back to `"fxos8700"` as the IIO name.
- Error reporting uses `dev_err()` and returns raw `PTR_ERR()` rather than `dev_err_probe()`, so probe deferral messages may be less refined.

## Test/Build Signals
- Build with the FXOS8700 I2C module enabled.
- Runtime signals include successful I2C regmap creation, core chip-ID validation, and IIO direct-mode attributes appearing for I2C-attached devices.
