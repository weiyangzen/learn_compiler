# Research: sources/linux/drivers/iio/imu/st_lsm9ds0/st_lsm9ds0_i2c.c

## Purpose

This file implements the I2C transport wrapper for the ST LSM9DS0/LSM303D IMU core. It resolves the device name, creates an 8-bit regmap with the I2C read flag, fills the shared wrapper state, and delegates to `st_lsm9ds0_probe()`.

## Important APIs/Data Structures

- `st_lsm9ds0_of_match[]`, `st_lsm9ds0_id_table[]`, and `st_lsm9ds0_acpi_match[]` provide OF, I2C, and ACPI matching.
- `st_lsm9ds0_regmap_config` uses 8-bit registers/values and `.read_flag_mask = 0x80`.
- `st_lsm9ds0_i2c_probe()` runs `st_sensors_dev_name_probe()`, allocates `struct st_lsm9ds0`, initializes regmap, and calls the core probe.

## Control Flow

- Probe normalizes `client->name` using common ST sensor name probing.
- It allocates wrapper state, stores parent device, selected name, and IRQ, and initializes regmap through `devm_regmap_init_i2c()`.
- It stores driver data on the I2C client and calls `st_lsm9ds0_probe(lsm9ds0, regmap)`.

## Dependencies

- I2C core and regmap-I2C backend.
- Common ST sensor I2C helper `st_sensors_dev_name_probe()`.
- Shared LSM9DS0 core and namespace `IIO_ST_SENSORS`.
- OF and ACPI modalias tables.

## Integration Points

- Binds to `st,lsm303d-imu`, `st,lsm9ds0-imu`, and ACPI `ACCL0001`.
- Uses the shared core to register accelerometer and magnetometer logical devices.
- The bus IRQ is passed through to common ST sensor data for both logical devices.

## Risks

- Name normalization mutates `client->name`; the final name must remain valid for both accel and magn settings lookup.
- ACPI matching only maps `ACCL0001` to the LSM303D name.
- Regmap errors are returned directly without `dev_err_probe()` context.

## Test/Build Signals

- Build signal: module registration through `module_i2c_driver(st_lsm9ds0_driver)`.
- Probe signal: I2C regmap should initialize and core probe should create two IIO devices.
- Match signal: OF/ACPI/I2C IDs should map to names known by common ST libraries.
- Namespace signal: module imports `IIO_ST_SENSORS`.
