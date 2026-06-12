# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/sf.h

## Purpose
This header provides small inline helpers for mlx5 SubFunction capability and sizing queries.

## Important APIs/Data Structures
`mlx5_sf_start_function_id` returns the firmware-provided base function id. Under `CONFIG_MLX5_SF`, `mlx5_sf_supported` checks the SF capability bit and `mlx5_sf_max_functions` returns either `max_num_sf` or `1 << log_max_sf`. Without SF support, these helpers return false or zero.

## Control Flow
The helpers are pure inline capability lookups. Callers check support before allocating or addressing SF resources and use the start id and max count to calculate valid function ids.

## Dependencies
The header depends on mlx5 core capability macros from `<linux/mlx5/driver.h>` and the `CONFIG_MLX5_SF` build symbol.

## Integration Points
SF management, IRQ allocation, and core load paths use these helpers to decide whether SF resources are available and how many functions can be exposed.

## Risks
Firmware can report either the newer explicit `max_num_sf` or older log value; callers must not assume both are populated. Build-time stubs hide SF support completely when the feature is disabled, so runtime probing cannot override the kernel configuration.

## Test/Build Signals
Build with and without `CONFIG_MLX5_SF`. Capability tests should cover unsupported devices, explicit max count, and fallback log-based count.
