# Research: sources/linux/fs/netfs/stats.c

## Purpose
`stats.c` defines netfs support-library counters and renders the combined netfs/FS-Cache statistics view.

## Important APIs/Data Structures
- Defines atomic counters for read helpers, write helpers, download/cache read/write operations, retries, writeback lock behavior, and folio_queue objects.
- Provides and exports `netfs_stats_show(struct seq_file *m, void *v)`.
- Calls `fscache_stats_show()` to append FS-Cache counters.

## Control Flow
There is no active control loop. Data path files increment/decrement atomics through `netfs_stat()`/`netfs_stat_d()` when stats are enabled. `netfs_stats_show()` formats grouped lines for reads, writes, zero ops, downloads, cache reads, uploads, cache writes, retries, object counts, and writeback lock behavior, then appends FS-Cache stats.

## Dependencies
Depends on `internal.h`, seq_file, exported FS-Cache stats, and `CONFIG_NETFS_STATS` declarations. Proc exposure is installed in `main.c`.

## Integration Points
Read, write, object, rolling-buffer, and FS-Cache code update these counters. `/proc/fs/netfs/stats` is the main consumer when configured.

## Risks
Counters are diagnostic only and can become misleading if updates are missed or error paths do not account symmetrically. Atomic values are snapshots without global consistency across related counters. The final FS-Cache stats call means this output depends on FS-Cache stats code even for netfs-focused diagnostics.

## Test/Build Signals
Enabled by `CONFIG_NETFS_STATS` and procfs creation in `main.c`. Runtime validation includes counters increasing under read/write/retry/writeback workloads and object counts returning to zero after request and folio_queue cleanup.
