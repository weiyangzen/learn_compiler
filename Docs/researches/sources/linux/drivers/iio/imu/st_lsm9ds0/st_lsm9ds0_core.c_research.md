# Research: sources/linux/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_core.c

## Purpose

This file implements the shared LSM9DS0/LSM303D IMU core by instantiating one common ST accelerometer IIO device and one common ST magnetometer IIO device on the same regmap. It also enables optional regulators before probing the child sensor functions.

## Important APIs/Data Structures

- `st_lsm9ds0_probe_accel()` looks up accelerometer settings, allocates an IIO device, fills `struct st_sensor_data`, and calls `st_accel_common_probe()`.
- `st_lsm9ds0_probe_magn()` performs the equivalent magnetometer setup through `st_magn_common_probe()`.
- `st_lsm9ds0_probe()` enables regulators and runs both child probe helpers.
- `struct st_lsm9ds0` carries parent device, name, IRQ, and resulting IIO device pointers.

## Control Flow

- The exported probe first enables `vdd` and `vddio` supplies using devm bulk regulator helpers.
- Accelerometer setup resolves settings by device name, allocates an IIO device with common ST private data, assigns sensor settings, IRQ, and regmap, then calls the common accelerometer probe.
- Magnetometer setup repeats the same pattern using magnetometer settings and common probe.
- If accelerometer setup fails, magnetometer setup is not attempted; if magnetometer setup fails, the error propagates after accelerometer has been devm-managed.

## Dependencies

- Common ST sensor core APIs from `<linux/iio/common/st_sensors.h>`.
- Common ST accelerometer and magnetometer settings/probe functions.
- Regulator bulk enable support.
- Regmap supplied by I2C or SPI wrapper.

## Integration Points

- Exported as `st_lsm9ds0_probe` in namespace `IIO_ST_SENSORS` for bus wrappers.
- Uses the same bus regmap for both accelerometer and magnetometer logical IIO devices.
- The `name` supplied by transport wrappers must be recognized by both `st_accel_get_settings()` and `st_magn_get_settings()`.

## Risks

- Device names are the key to settings lookup; firmware/modalias rewriting errors lead to `-ENODEV`.
- Both logical devices share one regmap and IRQ, so common ST library assumptions must support that sharing.
- Regulator handles are not stored in `struct st_lsm9ds0`; devm bulk enable handles lifecycle automatically but offers no per-sensor power control here.

## Test/Build Signals

- Build signal: module exports `st_lsm9ds0_probe` under `IIO_ST_SENSORS`.
- Probe signal: both common settings lookups should succeed for supported names.
- Runtime signal: two IIO devices, accelerometer and magnetometer, should register from one physical device.
- Power signal: missing mandatory regulator errors should be reported through `dev_err_probe()`.
