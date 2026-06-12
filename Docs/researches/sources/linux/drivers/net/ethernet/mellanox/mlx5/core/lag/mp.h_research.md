# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lag/mp.h

## Purpose
Declares the mlx5 LAG multipath interface and the small state block embedded in the LAG device. It also provides no-op inline fallbacks when eswitch support is not built.

## Important APIs/Data Structures
`enum mlx5_lag_port_affinity` defines normal, port-1, and port-2 affinity states. `struct lag_mp` contains the FIB notifier block, the currently tracked route metadata (`mfi`, priority, destination, prefix length), and the workqueue used by `mp.c`. Public APIs are `mlx5_lag_mp_reset()`, `mlx5_lag_mp_init()`, `mlx5_lag_mp_cleanup()`, and `mlx5_lag_is_multipath()`.

## Control Flow
The header itself has no runtime control flow, but it establishes compile-time branching. With `CONFIG_MLX5_ESWITCH`, callers link to the implementation in `mp.c`. Without it, init succeeds, cleanup/reset do nothing, and `mlx5_lag_is_multipath()` always returns false.

## Dependencies
Includes `lag.h` and `mlx5_core.h`, so it depends on the mlx5 LAG core types and `struct mlx5_core_dev`. Its public state references Linux notifier and workqueue types indirectly through included headers.

## Integration Points
Included by LAG core code that needs to initialize multipath tracking, clear stale FIB state on mode changes, or test whether a core device belongs to multipath LAG. The affinity enum is consumed internally by `mp.c` to translate route state into LAG tracker updates.

## Risks
The `fib.mfi` field is typed as `const void *` in the header although `mp.c` stores a `struct fib_info *`; this keeps the header from depending on route internals but weakens type checking. Fallback inlines can hide missing eswitch support at runtime because calls compile and return success/no-op.

## Test/Build Signals
Compile with and without `CONFIG_MLX5_ESWITCH` to verify both the real declarations and inline fallbacks. Runtime validation for the real path is covered through `mp.c` tests; non-eswitch builds should show no multipath activation and should not require FIB notifier symbols.
