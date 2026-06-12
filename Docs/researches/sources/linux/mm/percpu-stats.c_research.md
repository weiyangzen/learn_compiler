# Research: sources/linux/mm/percpu-stats.c

## Purpose
`percpu-stats.c` exposes debugfs statistics for the percpu allocator. It reports global allocation counters, saved first-chunk allocation info, and per-chunk allocation/fragmentation state.

## Important APIs and Data Structures
- Global `pcpu_stats` and `pcpu_stats_ai` are updated through helpers in `percpu-internal.h`.
- `percpu_stats_show()` formats the `/sys/kernel/debug/percpu_stats` output.
- `chunk_map_stats()` computes per-chunk allocation sizes, free fragments, contiguous free bytes, and min/median/max current allocation sizes.
- `find_max_nr_alloc()` sizes a temporary buffer for worst-case chunk fragment accounting.

## Control Flow
The show callback first samples the maximum number of allocations under `pcpu_lock`, allocates a vmalloc buffer large enough for positive allocation and negative free-fragment records, then reacquires the lock and retries if the estimate became stale. It prints allocation info, global stats, reserved chunk stats, and each chunk on every slot list. Per-chunk scanning uses `alloc_map` and `bound_map` to build fragment/allocation lengths, sorts them, and derives summary values.

## Dependencies
The file depends on debugfs, seq_file, list iteration over allocator slot lists, sorting, vmalloc/vfree, and the percpu internal metadata bitmaps.

## Integration Points
`late_initcall(init_percpu_stats_debugfs)` creates `percpu_stats`. The output reflects state maintained by allocator code through `pcpu_stats_*` inline helpers. It uses global chunk lists and special slots for reserved, first, sidelined, and to-depopulate chunks.

## Risks
The buffer sizing must tolerate concurrent allocator activity; the code handles growth by retrying. Statistics are read under `pcpu_lock`, so long output can hold the lock while formatting all chunks. Fragmentation calculations depend on `bound_map` being accurate for allocated areas and knowingly do not rely on it for free areas.

## Test/Build Signals
Build coverage requires `CONFIG_PERCPU_STATS` and debugfs. Runtime signals include presence of `/sys/kernel/debug/percpu_stats`, reasonable allocation counters, chunk labels, and fragmentation fields. Allocation failure for the temporary buffer returns `-ENOMEM`.
