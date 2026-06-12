# Research: sources/linux/drivers/iio/imu/bmi270/bmi270_i2c.c

## Purpose

This file is the I2C transport wrapper for the Bosch BMI260/BMI270 IIO driver. It binds firmware/device IDs to chip-info metadata, creates an I2C regmap, and delegates sensor initialization and IIO registration to the shared BMI270 core.

## Important APIs/Data Structures

- `bmi270_i2c_regmap_config` uses 8-bit registers and 8-bit values for I2C access.
- `bmi270_i2c_probe()` obtains chip info with `i2c_get_match_data()`, creates the regmap, and calls `bmi270_core_probe()`.
- `bmi270_i2c_id[]` maps `"bmi260"` and `"bmi270"` IDs to chip-info pointers.
- `bmi270_acpi_match[]` maps platform ACPI IDs such as `"BMI0160"` and `"BMI0260"` to BMI260 chip info.
- `bmi270_of_match[]` binds `"bosch,bmi260"` and `"bosch,bmi270"`.

## Control Flow

- I2C probe requires match data. Without chip info it returns `-ENODEV`.
- Regmap initialization wraps the I2C client with the local 8-bit config.
- The core performs chip-ID validation, firmware upload, IIO setup, triggers, and PM-facing behavior.
- Module lifecycle is handled by `module_i2c_driver()`.

## Dependencies

- Depends on I2C, regmap-I2C, IIO headers, PM helpers, module/device tables, and `bmi270.h`.
- Imports namespace `IIO_BMI270`.

## Integration Points

- ACPI IDs include compatibility/workaround mappings for devices that expose BMI260 under older or ambiguous IDs.
- Shared `bmi270_core_pm_ops` is attached to the I2C driver.
- The core may correct the chip variant after reading the actual chip ID.

## Risks

- Missing match data prevents probe, so every supported firmware ID must carry a valid chip-info pointer.
- ACPI compatibility mappings intentionally bind `"BMI0160"` to BMI260; changing them can alter platform ownership between BMI160 and BMI270 drivers.
- Firmware init-data loading is handled by the core but failures surface from this transport probe.

## Test/Build Signals

- Build signal: `CONFIG_BMI270_I2C` should compile and link with `IIO_BMI270` exports.
- Probe signal: matched I2C/ACPI/OF devices should initialize regmap and reach `bmi270_core_probe()`.
- Runtime signal: I2C regmap errors during chip ID or firmware upload identify transport-level issues.
