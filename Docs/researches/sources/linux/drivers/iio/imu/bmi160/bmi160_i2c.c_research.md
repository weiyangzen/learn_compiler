# Research: sources/linux/drivers/iio/imu/bmi160/bmi160_i2c.c

## Purpose

This file is the I2C transport wrapper for the Bosch BMI160/BMI120 IIO driver. It creates the I2C regmap, selects a device name, and delegates all sensor behavior to the shared BMI160 core.

## Important APIs/Data Structures

- `bmi160_i2c_probe()` initializes `devm_regmap_init_i2c()` with `bmi160_regmap_config` and calls `bmi160_core_probe()`.
- `bmi160_i2c_id[]` lists `"bmi120"` and `"bmi160"` I2C IDs.
- `bmi160_acpi_match[]` includes standard ACPI IDs plus the documented `"10EC5280"` firmware workaround ID.
- `bmi160_of_match[]` binds `"bosch,bmi120"` and `"bosch,bmi160"`.
- `bmi160_i2c_driver` installs probe, ID table, ACPI/OF tables, and shared PM ops.

## Control Flow

- On I2C probe, the wrapper creates a regmap over the client, chooses the I2C ID name when available or the device name otherwise, then calls `bmi160_core_probe(dev, regmap, name, false)`.
- The core handles reset, regulators, IIO registration, buffering, and interrupts.
- Module initialization and exit are handled by `module_i2c_driver()`.

## Dependencies

- Depends on I2C, regmap-I2C, module/device table support, PM helpers, and `bmi160.h`.
- Imports the core namespace `IIO_BMI160`.

## Integration Points

- Firmware enumeration can happen via I2C device IDs, ACPI IDs, or OF compatible strings.
- Shared runtime PM operations from `bmi160_core_pm_ops` are attached to the I2C driver.
- The `use_spi` core parameter is false, so the core skips the SPI dummy-read path.

## Risks

- ACPI contains a deliberate incorrect-ID workaround; removing it would regress affected handheld/laptop platforms.
- All actual sensor behavior depends on core exports; missing `MODULE_IMPORT_NS("IIO_BMI160")` can break module builds with namespace enforcement.
- Name selection differs depending on whether an I2C ID exists, which may affect userspace-visible IIO names.

## Test/Build Signals

- Build signal: `CONFIG_BMI160_I2C` should compile and link against the exported core symbols.
- Probe signal: a supported I2C/ACPI/OF match should create a regmap and then register the core IIO device.
- Runtime signal: I2C transaction failures surface during regmap initialization or core register access.
