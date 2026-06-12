# Research: sources/linux/fs/netfs/fscache_stats.c

## Purpose
`fscache_stats.c` owns FS-Cache operation counters and renders them into the shared netfs stats proc output.

## Important APIs/Data Structures
- Defines atomics for volumes, cookie LRU, acquires, invalidates, updates, relinquishes, resizes, no-space events, cache I/O, and DIO misfit events.
- Exports selected counters used by cache backends or external FS-Cache code: `fscache_n_updates`, `fscache_n_read`, `fscache_n_write`, `fscache_n_no_write_space`, `fscache_n_no_create_space`, `fscache_n_culled`, and `fscache_n_dio_misfit`.
- Provides `fscache_stats_show(struct seq_file *m)`.

## Control Flow
There is no active state machine. Callers increment/decrement atomics through helpers declared in `internal.h`. `fscache_stats_show()` prints grouped counter lines for cookies, acquires, LRU, invalidations, updates/resizes, relinquishes, no-space events, and cache I/O.

## Dependencies
Depends on `internal.h`, proc/seq formatting, timer state from `fscache_cookie_lru_timer`, and compile-time `CONFIG_FSCACHE_STATS` declarations.

## Integration Points
`netfs_stats_show()` in `stats.c` calls this at the end of the netfs stats output. Cookie, volume, and I/O code update these atomics as operations proceed. Cache backends may update exported counters for backend-level events.

## Risks
Atomic counters are observability only and not used for synchronization. Missing counter updates can mislead diagnostics but should not affect correctness. The LRU timer display subtracts `jiffies`, so interpretation is relative and can wrap in normal kernel fashion.

## Test/Build Signals
Enabled by `CONFIG_FSCACHE_STATS`; proc exposure is through `/proc/fs/netfs/stats` when stats/proc support is built. Useful runtime signals include nonzero acquires after cookie creation, LRU counters after inactive cookies, and resize/no-space counters under cache pressure or truncation workloads.
