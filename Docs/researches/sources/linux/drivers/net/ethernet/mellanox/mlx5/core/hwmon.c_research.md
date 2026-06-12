# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/hwmon.c

## Purpose
`hwmon.c` exposes mlx5 ASIC/platform and module temperature sensors through the Linux hwmon subsystem.

## Important APIs/Data Structures
`struct mlx5_hwmon` stores the mlx5 device, registered hwmon device, chip/temp channel metadata, temperature channel configuration, chip info, per-channel sensor descriptors, and ASIC/module sensor counts. `struct temp_channel_desc` stores an MTMP sensor index and label.

Public APIs are `mlx5_hwmon_dev_register()`, `mlx5_hwmon_dev_unregister()`, and `hwmon_get_sensor_name()`. Internal hwmon callbacks are `mlx5_hwmon_read()`, `mlx5_hwmon_write()`, `mlx5_hwmon_is_visible()`, and `mlx5_hwmon_read_string()`.

## Control Flow
Registration first checks MTMP register support, allocates state, queries MTCAP for ASIC sensor count and sensor map, probes whether the module sensor reports a temperature, allocates channel arrays, initializes channel info, maps sensor indexes, reads sensor labels, enables max-temperature tracking for each sensor, and registers a hwmon device named `mlx5`.

Reads query MTMP and expose current temperature, historical maximum, and critical threshold in millidegrees Celsius. Writes support `temp_reset_history` by issuing an MTMP max-temperature reset. Unregister removes the hwmon device and frees dynamic arrays.

## Dependencies
The file depends on `linux/hwmon.h`, mlx5 MTMP/MTCAP register access, mlx5 port module-number query, bitmap helpers, and `hwmon.h`.

## Integration Points
The core mlx5 device stores the created object in `mdev->hwmon`. Userspace reads hwmon sysfs attributes generated from the channel info. Other mlx5 code can retrieve labels through `hwmon_get_sensor_name()`.

## Risks
Sensor arrays are sized from firmware-reported counts and must stay zero-terminated for hwmon. Module thermal monitoring is inferred from nonzero temperature. Temperature conversion assumes MTMP units of 0.125 C. MTMP access failures abort initialization or individual reads.

## Test/Build Signals
Build requires `CONFIG_HWMON` for this implementation. Runtime signals include absence of hwmon registration when MTMP is unsupported, registration failure from `hwmon_device_register_with_info()`, and sysfs read/write errors when MTMP queries fail.
