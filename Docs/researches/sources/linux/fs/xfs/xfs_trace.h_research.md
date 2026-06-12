# Research: sources/linux/fs/xfs/xfs_trace.h

## Purpose
`xfs_trace.h` declares the XFS tracepoint surface for runtime diagnostics. It is not a stable ABI; the header explicitly says tracepoints can change at any time. The file defines `TRACE_SYSTEM xfs`, names the trace include file, forward-declares the XFS structures that tracepoints inspect, and groups hundreds of trace events around major XFS subsystems such as transactions, logging, buffer cache, inode lifecycle, allocation, btrees, deferred operations, reflink, fsmap, realtime groups, zoned devices, health monitoring, and media verification.

## Important APIs/Data Structures
- `TRACE_EVENT`, `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`, and subsystem-specific `DEFINE_*_EVENT` macros are the core API. Most tracepoints are implemented as event classes plus many named events that share the same payload and print format.
- The header forward-declares the XFS and log structures consumed by tracepoints, including `struct xfs_mount`, `struct xfs_trans`, `struct xfs_log_item`, `struct xfs_buf_log_item`, `struct xfs_dquot`, `struct xlog`, `struct xlog_ticket`, `struct xfs_btree_cur`, mapping records, intent records, group records, and health-monitor records.
- Trace payloads consistently use `TP_PROTO`, `TP_ARGS`, `TP_STRUCT__entry`, `TP_fast_assign`, and `TP_printk` to capture stable snapshots of object identity, block ranges, flags, LSNs, reservation sizes, inode numbers, allocation group numbers, realtime group numbers, and error codes.
- Symbolic helpers such as `XFS_ATTR_FILTER_FLAGS`, `XFS_LI_FLAGS`, health-monitor string tables, device string tables, and `TRACE_DEFINE_ENUM` declarations make numeric state readable in ftrace/perf output.
- Transaction-specific tracepoints include reservation calculation events, `xfs_log_get_max_trans_res`, `xfs_trans_alloc`, `xfs_trans_cancel`, `xfs_trans_commit`, `xfs_trans_dup`, `xfs_trans_free`, `xfs_trans_roll`, `xfs_trans_add_item`, `xfs_trans_commit_items`, and `xfs_trans_free_items`.
- Log-specific trace classes cover log grant accounting, log item state, AIL push/move/delete events, log recovery records and items, internal iclog state transitions, and explicit log force events.

## Control Flow
At compile time, Linux tracepoint generation includes this header to build the XFS tracepoint definitions. The header uses event classes to avoid duplicating payload descriptions: a class declares the fields and print format, and each `DEFINE_*_EVENT` instantiates named tracepoints for related call sites.

At runtime, XFS code calls generated helpers such as `trace_xfs_trans_commit`, `trace_xfs_buf_item_format`, or `trace_xlog_iclog_sync`. Each call evaluates the matching `TP_fast_assign` block, copies values out of the live XFS object into the trace entry, and formats them through `TP_printk` when the tracing consumer reads the event. The header therefore sits on the observation path rather than the mutation path: it describes what data is captured, but callers in other files decide when an event fires.

The file is organized roughly by subsystem. Early sections cover attribute listing, atomic-write calculations, per-AG/group/zoned state, inodegc and blockgc, allocation group reads, bmap and buffer events. Middle sections cover inode, quota, transaction, log, file I/O, mapping, extent busy, allocation, directory/attribute, recovery, btree, deferred operation, rmap, refcount, scrub-like error classes, reflink, fsmap, and transaction reservation events. Later sections cover inode unlink reloads, health/corruption state, pwork, fake-root btrees, inode walks, iclog state, delayed attribute state, shutdowns, in-memory btrees, exchange-range/maps, parent pointers, metadir/metafile reservation, freeblock reservation, health monitoring, and media verification.

## Dependencies
- Depends directly on the Linux tracepoint framework through `<linux/tracepoint.h>`.
- Depends on XFS type definitions being available to the eventual generated trace code. This header forward-declares many structures but the included call sites must still provide complete definitions for fields dereferenced in `TP_fast_assign`.
- Depends on common XFS constants and formatting helpers referenced in print expressions, such as group type strings, buffer flags, inode fields, quota fields, log ticket fields, transaction reservation fields, block conversion conventions, health monitor constants, and media/error enums.
- Depends on the trace include convention at the bottom of the file: `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE xfs_trace`.

## Integration Points
- Included by XFS implementation files that emit tracepoints, including the transaction implementation that calls transaction allocation, duplication, rolling, commit, cancel, free, and reservation trace helpers.
- Provides diagnostics for kernel tracing tools without changing XFS control decisions. Developers use these events to correlate metadata updates, log reservation pressure, AIL progress, buffer lifetime, btree mutations, allocation choices, quota accounting, and recovery behavior.
- The transaction and log sections integrate with `xfs_trans.c` through generated `trace_xfs_trans_*` and `trace_xfs_trans_resv_calc` helpers.
- The shared trace event classes define common vocabulary across XFS subsystems: device major/minor, inode number, AG/RTG identifiers, block ranges, owner values, log sequence numbers, flags, caller IP, errors, and object reference counts.

## Risks
- Trace payload code dereferences internal objects. A tracepoint placed before fields are initialized, after object teardown, or without required locks can record misleading data or trigger faults.
- Because the header is not a stable ABI, external scripts that parse event fields or formatted strings can break when fields, names, or formats change.
- Event class reuse reduces duplication but increases coupling: changing a class field or print format affects every event derived from it.
- Tracepoints in hot paths such as allocation, buffer cache, file I/O, and log grant handling must keep assignment work lightweight and avoid side effects.
- Formatting must preserve XFS unit conventions. Confusing `agbno`, `rgbno`, `fsbcount`, `bbcount`, byte offsets, and realtime extents would make trace output hard to diagnose.

## Test/Build Signals
- Build signals are primarily compile-time: tracepoint generation must succeed for every event class, `TRACE_DEFINE_ENUM`, and generated helper declaration.
- Enabling `CONFIG_TRACEPOINTS` should expose the named events under the XFS trace system and allow transaction events emitted from `xfs_trans.c` to link.
- Runtime smoke signals include enabling selected XFS events with ftrace/perf and confirming payloads include expected device, inode, block, reservation, LSN, state, and error fields.
- Regression tests that exercise transactions, log recovery, allocation, btrees, quota, reflink, exchange-range, health monitoring, and media verification provide broad tracepoint call coverage even though the tracepoints themselves should not alter behavior.
