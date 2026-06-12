# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/rsc_dump.h

## Purpose
Declares the mlx5 resource-dump API used by diagnostics and health reporters.

## Important APIs/Data Structures
- `MLX5_RSC_DUMP_ALL` is the wildcard object count.
- Opaque `struct mlx5_rsc_dump` and `struct mlx5_rsc_dump_cmd` hide implementation details.
- APIs cover create/destroy, init/cleanup, command create/destroy, and iterative dump retrieval.

## Control Flow
No standalone runtime flow. Users initialize per-device resource dump state, create a command from `struct mlx5_rsc_key`, call `mlx5_rsc_dump_next()` until no more data remains, then destroy the command.

## Dependencies
Depends on public mlx5 resource dump key definitions, mlx5 driver/core types, and page-based DMA buffers supplied by callers.

## Integration Points
Included by Ethernet health code and resource dump implementation.

## Risks
The API exposes an iterative protocol: callers must respect positive return values as "more data" and negative values as errors. Missing cleanup leaks PD/mkey state in the implementation.

## Test/Build Signals
Compile catches signature drift. Runtime validation is successful resource dump initialization and devlink health binary output.
