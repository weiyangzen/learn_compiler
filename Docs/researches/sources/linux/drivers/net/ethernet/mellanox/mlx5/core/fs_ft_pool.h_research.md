# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fs_ft_pool.h

## Purpose
`fs_ft_pool.h` declares the flow-table size pool API used by mlx5 flow steering code.

## Important APIs/Data Structures
The header exports pool lifecycle calls `mlx5_ft_pool_init()` and `mlx5_ft_pool_destroy()`, plus size accounting calls `mlx5_ft_pool_get_avail_sz()` and `mlx5_ft_pool_put_sz()`. The get function accepts a core device, flow-table type, and desired size; the put function returns a previously selected size.

## Control Flow
Callers initialize the pool on device or flow-steering setup, request a concrete size before creating a flow table, and return that size when the table is destroyed. Cleanup frees the private pool object.

## Dependencies
The header includes the mlx5 driver definitions and `fs_core.h` for flow-table type declarations and capability context.

## Integration Points
This header is consumed by flow-table allocation code and implemented by `fs_ft_pool.c`. It bridges generic flow-table creation with mlx5 firmware pool limitations.

## Risks
The API does not encode ownership or locking, so callers must keep allocation/release balanced and serialized as required by the surrounding flow steering code.

## Test/Build Signals
Compile failures show up where flow-table allocation references this API. Runtime validation is mostly indirect through allocation failures or warnings in `fs_ft_pool.c`.
