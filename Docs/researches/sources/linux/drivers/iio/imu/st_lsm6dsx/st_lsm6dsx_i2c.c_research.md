# Research: sources/linux/drivers/iio/imu/st_lsm6dsx/st_lsm6dsx_i2c.c

## Purpose

This file implements the I2C transport driver for the ST LSM6DSx IMU core. It matches many ST-compatible device names, creates an 8-bit regmap over I2C, determines the hardware ID from firmware or I2C ID data, and calls the shared probe.

## Important APIs/Data Structures

- `st_lsm6dsx_i2c_regmap_config` defines 8-bit register and value fields.
- `st_lsm6dsx_i2c_probe()` resolves `hw_id`, initializes I2C regmap, and calls `st_lsm6dsx_probe()`.
- `st_lsm6dsx_i2c_of_match[]` maps OF compatibles to `enum st_lsm6dsx_hw_id`.
- `st_lsm6dsx_i2c_acpi_match[]` maps ACPI IDs such as `SMO8B30` and `SMOCF00`.
- `st_lsm6dsx_i2c_id_table[]` maps legacy I2C modalias names to hardware IDs.

## Control Flow

- Probe first tries `device_get_match_data()` for firmware-provided match data, falls back to I2C ID `driver_data`, and rejects devices without an ID.
- It initializes regmap with `devm_regmap_init_i2c()`.
- It delegates the rest of initialization to `st_lsm6dsx_probe(&client->dev, client->irq, hw_id, regmap)`.

## Dependencies

- I2C core and regmap-I2C backend.
- Shared `st_lsm6dsx.h` declarations and exported core namespace.
- Firmware matching through OF and ACPI tables.
- PM ops exported by the shared core.

## Integration Points

- Binds to numerous `st,*` compatible strings and I2C modalias names that correspond to entries in the core settings table.
- Supplies the physical IRQ number to the core for FIFO/event handling.
- Uses `pm_sleep_ptr(&st_lsm6dsx_pm_ops)` so system sleep handling remains in the shared core.

## Risks

- Firmware match data and I2C ID driver data must remain synchronized with `enum st_lsm6dsx_hw_id`.
- ACPI support covers only a small subset of device IDs in this file.
- A missing or zero hardware ID causes `-EINVAL` before WHOAMI validation can run.

## Test/Build Signals

- Build signal: module registration through `module_i2c_driver(st_lsm6dsx_driver)`.
- Probe signal: regmap initialization succeeds, then core WHOAMI validation selects the settings entry.
- Match signal: each OF compatible should produce the intended hardware ID.
- Namespace signal: module imports `IIO_LSM6DSX`.
