# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/tout.h

## Purpose
This header defines mlx5 timeout identifiers and the public API for timeout initialization, firmware queries, cleanup, and lookup.

## Important APIs/Data Structures
`enum mlx5_timeouts_types` enumerates pre-init, initialization-segment, and DTOR-derived timeout categories. The API declares `mlx5_tout_init`, `mlx5_tout_cleanup`, `mlx5_tout_query_iseg`, `mlx5_tout_query_dtor`, and `_mlx5_tout_ms`. The macro `mlx5_tout_ms(dev, type)` expands symbolic names like `FW_INIT` to enum constants.

## Control Flow
Core code initializes timeout storage before firmware waits, queries firmware-provided values when the command interface becomes available, then reads values with `mlx5_tout_ms` throughout load, recovery, reset, and cleanup paths.

## Dependencies
The header depends on `struct mlx5_core_dev` and the implementation storing timeout state in the core device.

## Integration Points
`main.c` and health/reset/page-allocation code use this header to avoid hard-coded timeout constants spread across the driver.

## Risks
Adding a new enum requires updating the default table in `tout.c`; otherwise the default value will be zero. The macro depends on strict `MLX5_TO_<NAME>_MS` enum naming.

## Test/Build Signals
Build should catch enum/macro naming mismatches. Runtime tests should verify nonzero defaults for every timeout type and firmware override behavior.
