# Research: sources/linux/fs/xfs/scrub/fscounters_repair.c

## Purpose
`fscounters_repair.c` repairs filesystem summary counters by resetting in-core counters to values computed by the scrub phase.

## Important APIs/Data Structures
The single entry point is `xrep_fscounters`. It consumes `struct xchk_fscounters` from `sc->buf` and updates `m_icount`, `m_ifree`, `XC_FREE_BLOCKS`, and selected realtime free extent counters in `struct xfs_mount`.

## Control Flow
Repair first asserts that the filesystem remained frozen during calculation and repair. It traces the reset, writes the inode and free block percpu counters, updates realtime free extent counters for non-zoned filesystems, and directly updates `sb_frextents` when realtime groups are not using lazy counters.

## Dependencies
This file depends on the scrub setup having frozen the filesystem, on `fscounters.c` having computed stable values, and on XFS counter helpers such as `percpu_counter_set` and `xfs_set_freecounter`.

## Integration Points
It is invoked only after `xchk_fscounters` has populated `sc->buf`. Online repair requires v5/lazy superblock counter assumptions for data block counters, while realtime free extent handling still has non-lazy cases.

## Risks
Running without a freeze would race other writers and corrupt global accounting; the function returns `-EFSCORRUPTED` if `frozen` is false. Realtime delayed allocations are subtracted for the counter but not for `sb_frextents`, matching the comments.

## Test/Build Signals
Repair tests should force bad summary counters, ensure setup freezes the filesystem, confirm reset values match computed scrub values, and cover realtime, rtgroups, and zoned feature combinations.
