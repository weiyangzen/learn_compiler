# Research: sources/linux/fs/xfs/scrub/stats.c

## Purpose
This file implements optional online scrub statistics. It aggregates per-scrub-type invocation counts, outcome flags, retry counts, repair results, and elapsed check/repair time, and exposes snapshots plus clear operations through debugfs for global and per-mount stats objects.

## Important APIs/data structures
`struct xchk_scrub_stats` stores counters and runtime totals protected by `css_lock`. `struct xchk_stats` contains a debugfs root and one stats record per `XFS_SCRUB_TYPE_NR`. `name_map[]` maps scrub type ids to stable text names. Public APIs include `xchk_stats_merge`, `xchk_stats_register`, `xchk_stats_unregister`, `xchk_global_stats_setup/teardown`, and `xchk_mount_stats_alloc/free`.

## Control flow
`xchk_stats_merge` updates both global and mount stats via `xchk_stats_merge_one`. The merge path increments total invocations, classifies clean versus unclean output flags, adds retries, converts nanoseconds to microseconds, and accounts repair attempts/successes. Debugfs reads allocate a worst-case buffer, format one line per named scrub type, and return a single snapshot; writes to `clear_stats` parse the value `1` and zero all counters under their spinlocks.

## Dependencies
The code depends on `struct xfs_scrub_metadata` flags, `struct xchk_stats_run` from `stats.h`, XFS debugfs helpers, `howmany_64`, spinlocks, kvmalloc/kvfree, and the scrub type namespace from `xfs_fs.h`.

## Integration points
`scrub.c` records timing in `struct xchk_stats_run` and calls `xchk_stats_merge` after each non-`ENOENT` operation. Per-mount allocation attaches stats to `mp->m_scrub_stats`; global setup registers a top-level debugfs scrub directory.

## Risks
Formatting must remain in sync with the fields and `name_map`; otherwise debugfs consumers can misread columns. Counter updates are protected per scrub type but reads are string snapshots assembled without taking every lock, so results are diagnostic rather than transactional. Clear-all intentionally preserves the spinlock field by using `offsetof`.

## Test/build signals
This file is active under `CONFIG_XFS_ONLINE_SCRUB_STATS`; otherwise `stats.h` provides stubs. Useful signals are debugfs `scrub/stats` line output, `clear_stats` accepting only `1`, and increasing retry/repair timing after scrub operations.
