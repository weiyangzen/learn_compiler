# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fs_counters.c

## Purpose
`fs_counters.c` implements mlx5 flow counter allocation, destruction, direct queries, cached aging queries, bulk counter pooling, and periodic counter sampling for flow steering.

## Important APIs/Data Structures
`struct mlx5_fc_stats` stores the aging-counter xarray, the single-thread stats workqueue, delayed sampling work, sampling interval, bulk query buffer, and generic `mlx5_fs_pool` used for pooled flow counters. Public APIs include `mlx5_fc_create()`, `mlx5_fc_destroy()`, `mlx5_fc_id()`, `mlx5_fc_query()`, `mlx5_fc_query_cached()`, `mlx5_fc_query_cached_raw()`, `mlx5_fc_query_lastuse()`, `mlx5_init_fc_stats()`, `mlx5_cleanup_fc_stats()`, `mlx5_fc_queue_stats_work()`, and `mlx5_fc_update_sampling_interval()`.

Counter storage uses `struct mlx5_fc` and `struct mlx5_fc_bulk` from `fs_core.h`. A counter can be single, pool-acquired, or local (`MLX5_FC_TYPE_SINGLE`, `MLX5_FC_TYPE_POOL_ACQUIRED`, `MLX5_FC_TYPE_LOCAL`). Local counters are reference-counted by `fc_local_refcount` and exported through `mlx5_fc_local_create()`, `mlx5_fc_local_get()`, and `mlx5_fc_local_put()`.

## Control Flow
Initialization allocates `mlx5_fc_stats`, initializes the xarray, allocates a small bulk-query buffer, creates the `mlx5_fc` workqueue, initializes the counter pool, and queues periodic stats work. `mlx5_fc_stats_work()` requeues itself, grows the bulk query buffer when enough counters exist, then calls `mlx5_fc_stats_query_all_counters()`.

Bulk sampling walks aging counters in ID order under xarray locking. When a counter ID falls outside the current bulk window, the lock is dropped, `mlx5_cmd_fc_bulk_query()` fetches a hardware range, and the walk resumes. Counters added after a bulk query began are skipped by comparing the query timestamp with `counter->cache.lastuse`.

Creation attempts pooled allocation for aging counters when firmware supports bulk allocation, otherwise falls back to single allocation. Destruction removes aging counters from the xarray and releases them either to the pool or to firmware free.

## Dependencies
The file depends on `fs_core.h`, `fs_pool.h`, and `fs_cmd.h`, plus mlx5 command helpers such as `mlx5_cmd_fc_alloc()`, `mlx5_cmd_fc_bulk_alloc()`, `mlx5_cmd_fc_query()`, `mlx5_cmd_fc_bulk_query()`, and `mlx5_cmd_fc_free()`.

## Integration Points
Flow steering rules consume counter IDs from `mlx5_fc_id()`. Aging logic consumes cached packet, byte, and last-use data. The generic pool implementation in `fs_pool.c` supplies bulk index acquisition/release, while mlx5 command code owns actual firmware counter allocation.

## Risks
The xarray synchronization comments are important: user contexts create/destroy/query, while a single worker bulk-queries. Incorrect lifetime handling can expose freed counters during sampling. The bulk query buffer can fail to grow, leaving smaller bulk reads. Pooled release validates bitmap state and warns when a counter is released twice or from the wrong state.

## Test/Build Signals
Compile coverage requires `fs_pool` and command helpers. Runtime signals include "Error doing bulk query", warnings about bulk buffer allocation failure, "Freeing bulk before all counters were released", and warnings for releasing a counter not acquired from the pool.
