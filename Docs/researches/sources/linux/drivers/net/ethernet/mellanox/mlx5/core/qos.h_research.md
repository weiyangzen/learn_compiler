# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/qos.h

## Purpose
This header declares the mlx5 NIC QoS scheduling API and logging macros used by QoS code.

## Important APIs/Data Structures
It defines `MLX5_DEBUG_QOS_MASK` plus `qos_err()`, `qos_warn()`, and `qos_dbg()` wrappers over mlx5 core logging. It declares support probing, max leaf count, create root/inner/leaf node, update node, and destroy node functions. No structs are defined here.

## Control Flow
The header has no runtime control flow. Callers include it to compile against the QoS node-management functions implemented in `qos.c`.

## Dependencies
It depends on `mlx5_core.h` for `struct mlx5_core_dev`, logging helpers, and basic mlx5 types.

## Integration Points
NIC QoS users include this header when constructing scheduling trees or checking whether NIC queue scheduling is available. The debug mask aligns QoS logs with mlx5 core masked debug logging.

## Risks
The API does not encode hierarchy ownership or lifetime, so callers must pair creates and destroys and serialize updates as needed. Logging macros assume a valid `mlx5_core_dev`.

## Test/Build Signals
Compilation verifies prototypes and include guards. Runtime behavior is covered through `qos.c` callers and firmware scheduling command results.
