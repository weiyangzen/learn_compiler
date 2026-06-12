# Research: sources/linux/drivers/iio/accel/bmi088-accel-i2c.c

## Purpose

This file is the I2C bus wrapper for the shared BMI088 accelerometer core. It binds Bosch BMI085/BMI088/BMI090L accelerometer-compatible I2C devices, initializes the regmap, and delegates operation to the core.

## Important APIs/Data Structures

`bmi088_accel_probe()` initializes the I2C regmap using `bmi088_regmap_conf` and passes `id->driver_data` as the chip type. `bmi088_accel_remove()` calls the shared core remove path. `bmi088_of_match[]` and `bmi088_accel_id[]` expose OF and I2C modalias bindings.

## Control Flow

On probe, the wrapper calls `devm_regmap_init_i2c()`. If regmap setup succeeds, it invokes `bmi088_accel_core_probe()` with the device, regmap, IRQ, and type from the I2C ID table. Remove calls `bmi088_accel_core_remove()` so the core unregisters IIO, disables runtime PM, and powers the sensor down.

## Dependencies

The driver depends on Linux I2C, regmap, module/device matching, and the `IIO_BMI088` namespace exported by the core. The `.driver.pm` field references `bmi088_accel_pm_ops`.

## Integration Points

The registered driver name is `bmi088_accel_i2c`. It supplies transport-level access only; the IIO channels, sysfs attributes, PM sequencing, and chip validation are all in `bmi088-accel-core.c`.

## Risks

The probe dereferences `id->driver_data`, so successful binding is expected to provide an I2C device ID. OF-only matching paths should be checked to ensure the I2C core supplies compatible match data or an ID fallback. No local IRQ functionality is used by the core in this file set.

## Test/Build Signals

Build requires I2C, regmap, and the BMI088 core. Runtime signals are successful I2C regmap creation, core probe, raw accel/temp reads, scale and sample-frequency sysfs operations, runtime PM callbacks, and clean remove.
