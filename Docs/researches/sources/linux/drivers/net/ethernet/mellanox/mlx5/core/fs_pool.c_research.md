# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fs_pool.c

## Purpose
`fs_pool.c` implements a generic bulk-resource pool for flow steering resources. It lets specific resources allocate a firmware bulk, hand out individual indexes from a bitmap, and keep fully used, partially used, and unused bulks on separate lists.

## Important APIs/Data Structures
The implementation works with `struct mlx5_fs_bulk`, `struct mlx5_fs_pool_index`, `struct mlx5_fs_pool`, and callback table `struct mlx5_fs_pool_ops` from `fs_pool.h`. Public functions include `mlx5_fs_bulk_init()`, `mlx5_fs_bulk_bitmap_alloc()`, `mlx5_fs_bulk_cleanup()`, `mlx5_fs_bulk_get_free_amount()`, `mlx5_fs_pool_init()`, `mlx5_fs_pool_cleanup()`, `mlx5_fs_pool_acquire_index()`, and `mlx5_fs_pool_release_index()`.

## Control Flow
A resource-specific user initializes a pool with create, destroy, and threshold-update callbacks. Acquiring first tries a partially used bulk, then an unused bulk, then allocates a new bulk. The selected bit is cleared, and pool accounting moves the bulk between lists as needed. Releasing sets the bit, increments available units, decrements used units, and either moves the bulk back to partially used, caches it as unused, or destroys it if free capacity exceeds the threshold.

## Dependencies
The file depends on mlx5 core definitions and standard kernel bitmap/list/mutex APIs. Resource-specific behavior is injected through `mlx5_fs_pool_ops`.

## Integration Points
`fs_counters.c` uses this pool for flow counter bulk allocation. Other flow steering resources can reuse the same generic bitmap/list accounting as long as they implement the callback contract.

## Risks
`pool_lock` protects all pool lists and counters. Double release is detected by `test_bit()` and returns `-EINVAL`. Cleanup attempts to destroy every remaining bulk, so resource-specific `bulk_destroy` must reject busy bulks if needed. Threshold correctness is delegated to the resource-specific callback.

## Test/Build Signals
Build failures tend to indicate mismatched callback signatures or structure fields. Runtime signals include `WARN_ON_ONCE` for missing callbacks or impossible acquire states, `-ENOENT` when a new bulk cannot be created, and `-EINVAL` on invalid release.
