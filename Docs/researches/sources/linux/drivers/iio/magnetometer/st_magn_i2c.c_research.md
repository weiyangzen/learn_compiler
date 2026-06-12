# Research: sources/linux/drivers/iio/magnetometer/st_magn_i2c.c

## Purpose
Provides the I2C transport binding for the shared ST magnetometer core.

## Important APIs/Data Structures
`st_magn_of_match[]` maps ST magnetometer compatibles to shared device-name strings. `st_magn_id_table[]` provides legacy I2C IDs. `st_magn_i2c_probe()` allocates an IIO device and initializes `struct st_sensor_data`.

## Control Flow
Probe normalizes the client name with `st_sensors_dev_name_probe()`, finds sensor settings through `st_magn_get_settings()`, allocates the IIO device, stores the settings in private data, configures I2C transfers through `st_sensors_i2c_configure()`, enables power, and hands off to `st_magn_common_probe()`.

## Dependencies
Depends on I2C, IIO core, ST common sensor infrastructure, ST I2C transport helpers, and the shared magnetometer header.

## Integration Points
Registers as driver `"st-magn-i2c"`. It is the I2C entry point for devices whose detailed behavior is handled by `st_magn_core.c`.

## Risks
Probe is sensitive to naming consistency between OF data, I2C IDs, `st_magn.h`, and the settings table. It has no device-specific fallback after `st_magn_get_settings()` fails.

## Test/Build Signals
Build requires ST I2C helper symbols from namespace `IIO_ST_SENSORS`. Runtime tests should confirm OF and legacy ID matching, regulator/power enable success, and common probe registration.
