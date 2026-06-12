# Research: sources/linux/fs/xfs/xfs_zone_info.c

## Purpose
This file prints zoned XFS runtime statistics to a seq_file. It turns internal open-zone, free-counter, GC, and reclaim-bucket state into human-readable diagnostic output.

## Important APIs/data structures
The exported function is `xfs_zoned_show_stats`. Helpers are `xfs_write_hint_to_str`, `xfs_show_open_zone`, and `xfs_show_full_zone_used_distribution`. It reads `struct xfs_zone_info`, `struct xfs_open_zone`, realtime group rmap inode `i_used_blocks`, mount free counters, and open-zone limits.

## Control flow
`xfs_zoned_show_stats` prints free and reserved realtime counters, whether reservations or GC are required, total/free zone counts, open-zone limits and current counts, each open zone, and a distribution of fully written reclaimable zones by used-block percentage bucket. It holds `zi_open_zones_lock` while walking open zones and `zi_used_buckets_lock` while summarizing buckets.

## Dependencies
The file depends on seq_file output, XFS free-counter helpers, realtime group helpers, zoned allocator private structures, write-life hint constants, and `xfs_zoned_need_gc`.

## Integration points
The stats function is called by broader XFS stats/debug display code to append zoned-specific state. It reflects accounting maintained by `xfs_zone_alloc.c`, `xfs_zone_space_resv.c`, and `xfs_zone_gc.c`.

## Risks
This is diagnostic code, but incorrect locking could print inconsistent or racing open-zone data. The “100%” full-zone count is derived by subtracting multiple categories; accounting bugs elsewhere can produce misleading totals.

## Test/build signals
Build with zoned XFS enabled. Runtime signals include stats output after mount, writes that open/fill zones, frees that create reclaim buckets, GC activity, and reservation waiters. Lockdep should remain quiet while reading stats under concurrent writeback/GC.
