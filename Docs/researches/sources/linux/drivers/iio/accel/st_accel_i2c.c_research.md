# Research: sources/linux/drivers/iio/accel/st_accel_i2c.c

## Purpose

This file is the I2C bus front end for the ST accelerometer common driver. It maps I2C, OF, and ACPI IDs to common accelerometer device names, configures ST I2C register access, enables power, and delegates initialization to the common core.

## Important APIs/Data Structures

- `st_accel_of_match` maps firmware compatibles to device-name strings used by `st_accel_get_settings()`.
- `st_accel_acpi_match` maps ACPI IDs to supported accelerometer names.
- `st_accel_id_table` exposes I2C modalias IDs for many ST-compatible accelerometers.
- `st_accel_i2c_probe()` is the only driver-specific control path and prepares `struct st_sensor_data` for the core.
- `st_accel_driver` registers the Linux `i2c_driver`.

## Control Flow

- Probe normalizes the device name with `st_sensors_dev_name_probe()`.
- It looks up common settings by `client->name`; an unknown name returns `-ENODEV`.
- It allocates an IIO device, stores the settings pointer in private `struct st_sensor_data`, and configures I2C access with `st_sensors_i2c_configure()`.
- It enables sensor power through `st_sensors_power_enable()` and calls `st_accel_common_probe()`.

## Dependencies

- Linux I2C, module, mod_devicetable, and IIO core APIs.
- ST common I2C helpers from `linux/iio/common/st_sensors_i2c.h`.
- Shared accelerometer declarations and device-name macros from `st_accel.h`.

## Integration Points

- OF compatible strings and ACPI IDs bind platform firmware to the common ST accelerometer core.
- The I2C front end shares the same settings table and IIO behavior as the SPI front end after bus configuration.
- Module namespace import `IIO_ST_SENSORS` is required for common ST symbols.

## Risks

- The probe path depends on `client->name` matching the settings table after `st_sensors_dev_name_probe()` has adjusted it.
- Adding a device requires synchronized updates to OF match, I2C ID table, header name macros, and core settings.
- Power is enabled before common probe; failure cleanup relies on devm/common helper behavior outside this file.

## Test/Build Signals

- Build signal: `module_i2c_driver(st_accel_driver)` and the OF/ACPI/I2C device tables compile with ST common I2C support.
- Probe signal: settings lookup, IIO allocation, I2C configuration, power enable, and `st_accel_common_probe()` succeed.
- Runtime signal: the resulting IIO device exposes the common core's raw, scale, sampling-frequency, mount-matrix, buffer, and trigger behavior over I2C.
