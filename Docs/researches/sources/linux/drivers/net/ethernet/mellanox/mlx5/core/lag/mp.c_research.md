# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lag/mp.c

## Purpose
Implements mlx5 LAG multipath offload control for IPv4 FIB routes. The file watches route and nexthop notifier events, decides whether the active route should use both LAG ports or a single preferred port, and activates LAG in `MLX5_LAG_MODE_MULTIPATH` when a two-port multipath route is observed.

## Important APIs/Data Structures
The exported APIs are `mlx5_lag_is_multipath()`, `mlx5_lag_mp_init()`, `mlx5_lag_mp_cleanup()`, and `mlx5_lag_mp_reset()`. `struct mlx5_fib_event_work` snapshots FIB notifier data for async processing, while `ldev->lag_mp.fib` stores the tracked `fib_info`, priority, destination, and prefix length. `mlx5_lag_set_port_affinity()` synthesizes a `lag_tracker` and calls `mlx5_modify_lag()` to steer traffic to both ports or a single port.

## Control Flow
Initialization clears stale FIB state, creates a single-thread workqueue, and registers an IPv4 FIB notifier. The notifier rejects non-IPv4 events and unsupported LAG states, takes a reference on the relevant `fib_info`, queues work, and returns. The worker runs under `rtnl_lock()`, handles route replace/delete or nexthop add/delete, releases the held FIB reference, and frees the work item. Route events select the first two mlx5 LAG nexthop devices, reject duplicate-device multipath, activate multipath LAG on the first usable two-port route, and update affinity for single-path fallback.

## Dependencies
Uses Linux FIB/nexthop notifier APIs, RTNL locking, workqueues, `fib_info_hold()/fib_info_put()`, LAG helpers from `lag/lag.h`, eswitch multipath prerequisite checks, and mlx5 event notifier chains for `MLX5_DEV_EVENT_PORT_AFFINITY`.

## Integration Points
Integrates with the mlx5 LAG core through `mlx5_activate_lag()`, `mlx5_modify_lag()`, `mlx5_lag_pf()`, and device-index helpers. Eswitch code gates whether multipath is legal. Upper mlx5 consumers query `mlx5_lag_is_multipath()` to adapt behavior when LAG is in multipath mode.

## Risks
The tracked `fib_info` can become stale if route-delete events are missed, hence reset paths explicitly clear it. Affinity logic assumes two supported ports and indexes affinity as 1-based device sequence. Async notifier handling depends on correct FIB reference ownership and workqueue flushing during notifier unregister. Route priority and prefix-length selection are subtle and could reject or replace the wrong tracked route if routing semantics change.

## Test/Build Signals
Build coverage requires `CONFIG_MLX5_ESWITCH` and IPv4 FIB notifier support. Runtime signals include mlx5 warnings for duplicate nexthop devices or invalid affinity, LAG mode transitions to `MLX5_LAG_MODE_MULTIPATH`, and traffic failover behavior on FIB nexthop add/delete. Useful tests are route replace/delete, single-nexthop fallback, two-port ECMP activation, and cleanup while work is queued.
