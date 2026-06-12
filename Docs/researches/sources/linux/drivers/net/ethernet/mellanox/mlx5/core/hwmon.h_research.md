# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/hwmon.h

## Purpose
`hwmon.h` declares mlx5 hwmon registration helpers and provides no-op stubs when hwmon support is disabled.

## Important APIs/Data Structures
When `CONFIG_HWMON` is enabled, it declares `mlx5_hwmon_dev_register()`, `mlx5_hwmon_dev_unregister()`, and `hwmon_get_sensor_name()`. When disabled, register returns success and unregister is an empty inline function.

## Control Flow
Core driver code can call registration and unregister unconditionally. The header compiles those calls either to real implementation hooks or to no-op stubs depending on configuration.

## Dependencies
The header includes `linux/mlx5/driver.h` for `struct mlx5_core_dev` and `struct mlx5_hwmon` declarations.

## Integration Points
Implemented by `hwmon.c`, consumed by mlx5 core lifecycle code that wants optional temperature sensor exposure.

## Risks
When hwmon is disabled, `hwmon_get_sensor_name()` is not declared by the fallback branch, so callers must be under compatible configuration guards.

## Test/Build Signals
Configuration coverage should build both `CONFIG_HWMON=y/m` and disabled cases. Runtime behavior with hwmon disabled is intentionally silent success.
