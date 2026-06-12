# Research: sources/linux/fs/xfs/scrub/stats.h

## Purpose
This header declares the online scrub statistics interface and provides no-op fallbacks when statistics are not built. It lets scrub dispatch code record timing and outcome data without scattering configuration checks.

## Important APIs/data structures
`struct xchk_stats_run` is the per-operation accumulator containing scrub and repair nanoseconds, retry count, and booleans for repair attempted/succeeded. When `CONFIG_XFS_ONLINE_SCRUB_STATS` is enabled, the header declares global setup/teardown, per-mount allocation/free, debugfs register/unregister, `xchk_stats_merge`, `xchk_stats_now`, and `xchk_stats_elapsed_ns`.

## Control flow
Scrub code samples `xchk_stats_now` before a phase, adds `xchk_stats_elapsed_ns` afterward, and passes the accumulated `xchk_stats_run` to `xchk_stats_merge`. The elapsed helper charges at least one nanosecond if the clock did not advance, preventing zero-duration reporting. In disabled builds all functions/macros collapse to zero or no-op expressions.

## Dependencies
The enabled declarations depend on `struct xfs_mount`, `struct xfs_scrub_metadata`, `struct dentry`, and `ktime_get_ns`. The disabled stubs are macro definitions that must preserve expression validity for callers.

## Integration points
`scrub.c` uses this header for timing and merge calls; `stats.c` provides the enabled implementation. Mount setup/teardown code outside the listed files can allocate and register per-mount stats through the declared API.

## Risks
The disabled macros must avoid evaluating arguments with side effects in surprising ways; `xchk_stats_elapsed_ns(x)` uses `0 * (x)` to type-check while yielding zero. The runtime accounting depends on callers setting repair booleans consistently around `xrep_attempt`.

## Test/build signals
Build both `CONFIG_XFS_ONLINE_SCRUB_STATS=y` and disabled configurations. In enabled builds, debugfs stats should show nonzero runtimes and counters after scrub; in disabled builds, callers should compile without unresolved symbols and with no stats side effects.
