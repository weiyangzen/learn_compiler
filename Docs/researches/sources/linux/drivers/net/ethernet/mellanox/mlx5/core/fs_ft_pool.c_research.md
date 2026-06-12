# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fs_ft_pool.c

## Purpose
`fs_ft_pool.c` tracks software-side availability of firmware flow-table size pools. Firmware exposes fixed table-size pools but does not report current usage, so this file accounts for remaining allocations per supported table size.

## Important APIs/Data Structures
`FT_POOLS` lists supported sizes from large to small plus a size-1 termination-table pool. `FT_SIZE` is the virtual pool space for each size class. `struct mlx5_ft_pool` stores remaining counts in `ft_left[]`.

Exported functions are `mlx5_ft_pool_init()`, `mlx5_ft_pool_destroy()`, `mlx5_ft_pool_get_avail_sz()`, and `mlx5_ft_pool_put_sz()`.

## Control Flow
Initialization allocates `dev->priv.ft_pool` and fills `ft_left[i]` with `FT_SIZE / FT_POOLS[i]`. Allocation computes the firmware maximum table size for the requested table type through `MLX5_CAP_FLOWTABLE_TYPE()`, scans size classes for an available class that can satisfy `desired_size`, decrements that class, and returns the selected size. Release scans for an exact size match and increments the corresponding counter.

## Dependencies
The file depends on `fs_ft_pool.h` and indirectly on `fs_core.h` for `enum fs_flow_table_type` and flow-table capability helpers.

## Integration Points
Flow table creation code uses this pool to pick a firmware-compatible table size and to return that size after destruction. It stores state in `mlx5_core_dev::priv.ft_pool`.

## Risks
The implementation assumes `FT_POOLS` order matches firmware pools. It has no explicit lock in this file, so callers must ensure appropriate serialization if allocation can race. Releasing an unknown size triggers a `WARN_ONCE`, which indicates table accounting drift.

## Test/Build Signals
Build checks validate the private device fields and flow-table capability macro. Runtime signals include zero returned from `mlx5_ft_pool_get_avail_sz()` when no pool can satisfy a request and `WARN_ONCE` for unrecognized released sizes.
