# Research: sources/linux/fs/xfs/scrub/fscounters.c

## Purpose
`fscounters.c` scrubs global filesystem summary counters by computing expected inode, free inode, free block, and realtime free extent counts and comparing them to live percpu counters.

## Important APIs/Data Structures
Main entry points are `xchk_setup_fscounters` and `xchk_fscounters`. The shared state is `struct xchk_fscounters` from `fscounters.h`, carrying expected counts, inode count bounds, realtime delayed extents, and freeze state.

## Control Flow
Setup optionally enables drain gates, allocates state, records valid inode count bounds, warms per-AG AGI/AGF state, and may freeze the filesystem for try-harder or repair-capable checks. Scrub snapshots percpu counters, rejects obviously invalid values, aggregates per-AG in-core counters, counts realtime free extents when supported, and compares expected values against before/after counter ranges. Unstable unfrozen comparisons return `-EDEADLOCK` so userspace can retry with stronger freeze permissions.

## Dependencies
This file depends on per-AG headers, AGF/AGI readers, allocation and inode btrees, realtime bitmap queries, superblock freeze/thaw APIs, percpu counters, and scrub error-state helpers.

## Integration Points
Repair reuses the computed `xchk_fscounters` values in `fscounters_repair.c`. Health updates mark `XFS_SICK_FS_COUNTERS` through the scrub framework. The setup cleanup hook thaws the filesystem if this scrub froze it.

## Risks
Lockless aggregation can see transient mismatch on active filesystems; the code balances this with variance/range checks and freeze retry. Pre-lazysbcount filesystems need btree block counting. Zoned realtime filesystems intentionally skip frextent verification.

## Test/Build Signals
Tests should cover quiet and busy filesystems, repair mode exact matching, pre-lazysbcount btree block paths, realtime and zoned configurations, freeze/thaw cleanup, and tracepoints `trace_xchk_fscounters_*`.
