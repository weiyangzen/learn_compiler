# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fs_pool.h

## Purpose
`fs_pool.h` defines the generic bulk-resource pooling interface used by mlx5 flow steering resource managers.

## Important APIs/Data Structures
`struct mlx5_fs_bulk` stores a list node, bulk length, and free-index bitmap. `struct mlx5_fs_pool_index` identifies a single acquired unit by bulk pointer and index. `struct mlx5_fs_pool_ops` provides resource-specific `bulk_create`, `bulk_destroy`, and `update_threshold` callbacks. `struct mlx5_fs_pool` stores device/context pointers, the pool mutex, three state lists, counters, threshold, and ops pointer.

The header declares bulk helpers and pool lifecycle/acquire/release functions.

## Control Flow
Users initialize a pool with callbacks, acquire indexes into a returned `mlx5_fs_pool_index`, and release the same index later. Cleanup destroys all bulks still tracked by the pool.

## Dependencies
The header includes `linux/mlx5/driver.h` and uses kernel list, bitmap, and mutex types through included kernel headers.

## Integration Points
It is implemented by `fs_pool.c` and consumed by `fs_counters.c` for pooled flow counters.

## Risks
The callback contract is essential: `bulk_create` must initialize a usable `mlx5_fs_bulk`, `bulk_destroy` must free it safely, and `update_threshold` must keep unused-bulk retention bounded. Callers must not release an index after its bulk was destroyed.

## Test/Build Signals
Compile-time users validate structure layout and prototypes. Runtime issues appear as pool warnings, failed allocations, or resource-specific destroy errors.
