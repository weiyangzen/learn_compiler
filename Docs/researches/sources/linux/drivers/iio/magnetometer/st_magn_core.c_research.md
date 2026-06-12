# Research: sources/linux/drivers/iio/magnetometer/st_magn_core.c

## Purpose
Implements the bus-neutral STMicroelectronics magnetometer IIO core for multiple LSM/LIS/IIS magnetometer variants.

## Important APIs/Data Structures
The central data is `st_magn_sensors_settings[]`, a table of `struct st_sensor_settings` entries covering WAI IDs, supported names, channel layouts, ODRs, power bits, full-scale gains, BDU, DRDY IRQs, SPI mode bits, multiread behavior, and boot times. Four channel arrays describe endian/register differences. `magn_info` provides raw, scale, sample-frequency, sysfs attribute, and debugfs hooks.

## Control Flow
Bus wrappers allocate and configure `struct st_sensor_data`, then call `st_magn_common_probe()`. The common probe verifies device ID, assigns channel metadata, reads the mount matrix, initializes default full scale and ODR, initializes the sensor through ST common helpers, allocates the ring, optionally allocates a trigger, and registers the IIO device. Raw reads delegate to `st_sensors_read_info_raw()`, while writes route scale and ODR changes to common helper functions.

## Dependencies
Depends heavily on `linux/iio/common/st_sensors.h`, IIO core, IIO triggers, sysfs helpers, and `st_magn.h`.

## Integration Points
Exports `st_magn_get_settings()` and `st_magn_common_probe()` in namespace `IIO_ST_SENSORS`. Integrated by the I2C and SPI transport files.

## Risks
The settings table is the behavioral contract; wrong register addresses, gains, endian flags, or WAI mappings break specific variants. Some legacy devices have no valid WAI or variant-specific Z-axis gain, increasing table-maintenance risk.

## Test/Build Signals
Build requires ST common sensor infrastructure. Useful runtime signals are successful WAI verification, valid `sampling_frequency_available`, valid `in_magn_scale_available`, raw XYZ reads, mount-matrix sysfs output, and triggered-buffer samples.
