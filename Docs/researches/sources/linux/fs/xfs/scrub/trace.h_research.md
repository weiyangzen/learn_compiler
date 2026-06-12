# Research: sources/linux/fs/xfs/scrub/trace.h

## Purpose
This header declares the `xfs_scrub` tracepoint system. It provides symbolic string maps and event classes for scrub dispatch, vector scrub, errors, btree checks, xfile/xfarray activity, repair rebuild/reap paths, directory/parent/symlink repair, and realtime repair diagnostics.

## Important APIs/data structures
The file defines `TRACE_SYSTEM xfs_scrub`, forward-declares scrub support types, registers enum values with `TRACE_DEFINE_ENUM`, and declares many `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, and `DEFINE_EVENT` blocks. Important shared string maps include `XFS_SCRUB_TYPE_STRINGS`, `XFS_SCRUB_FLAG_STRINGS`, and `XFS_SCRUB_STATE_STRINGS`. Event families include `xchk_class`, vector scrub classes, block/inode/fork error classes, xfile events, xfarray sort events, tempfile events, and repair-specific classes.

## Control flow
When included normally, the header provides tracepoint declarations. When included from `trace.c` with `CREATE_TRACE_POINTS`, it emits definitions. Each event captures selected fields in `TP_fast_assign` and formats them with `TP_printk`, often using symbolic string maps and dynamic arrays for names or targets.

## Dependencies
The header depends on Linux tracepoint macros, XFS constants, scrub state flags, btree/rmap/quota/directory/realtime data structures, and helper functions/types made visible before inclusion from `trace.c`. Realtime repair events are conditionally compiled under `CONFIG_XFS_RT`.

## Integration points
All listed implementation files use tracepoints from this header: scrub dispatch emits start/done/vector events, temp file code emits creation/prealloc/copyin events, xfarray emits creation/sort events, symlink repair emits salvage/rebuild/reset events, and realtime repair emits bitmap/rmap diagnostics.

## Risks
Tracepoints are explicitly not stable ABI, but format changes can still disrupt diagnostics. Event payloads must avoid dereferencing invalid pointers on error paths, and dynamic arrays must use correct lengths. Enum/string maps must stay aligned with scrub type and flag definitions to keep traces readable.

## Test/build signals
Build signals are tracepoint macro compilation and successful generation from `trace.c`. Runtime signals include visible `/sys/kernel/tracing/events/xfs_scrub/*` events, meaningful symbolic type/flag output, and no trace-related faults under error injection.
