# Research: sources/linux/fs/ocfs2/ocfs2_trace.h

## Purpose
`ocfs2_trace.h` declares the OCFS2 tracepoint surface using Linux tracepoint macros. It provides reusable event classes for common argument shapes and then defines trace events for allocation, truncate logs, local allocation, group allocation, refcounting, file I/O, inode lifecycle, slot/recovery, superblock/mount, xattr, reservations, quota, directory operations, namespace operations, dentry operations, export handles, journaling, recovery, buffer I/O, and metadata caching.

## Important APIs/Data Structures
- `TRACE_SYSTEM ocfs2` assigns all events to the OCFS2 trace subsystem.
- Generic `DECLARE_EVENT_CLASS` blocks cover common payload shapes: int, uint, ull, pointer, string, pairs/triples/quads of integers, btree operations, truncate log operations, refcount tree operations, xattr lookup, and dentry operations.
- `DEFINE_OCFS2_*_EVENT` macros instantiate events from these reusable classes.
- `TRACE_EVENT(...)` declarations define specialized payloads and print formats where generic event classes are insufficient.
- The namei-specific block defines events such as `ocfs2_lookup`, `ocfs2_mkdir`, `ocfs2_create`, `ocfs2_unlink`, `ocfs2_symlink_create`, `ocfs2_mv_orphaned_inode_to_new`, `ocfs2_mknod`, `ocfs2_link`, `ocfs2_rename`, `ocfs2_rename_target_exists`, `ocfs2_rename_over_existing`, `ocfs2_symlink_begin`, `ocfs2_blkno_stringify`, `ocfs2_orphan_add_*`, and `ocfs2_orphan_del`.
- The final `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` values allow the trace event generator to find this header.

## Control Flow
The header is preprocessor-driven. Including it with normal guards declares event classes and events. The Linux trace infrastructure later re-includes it through `trace/define_trace.h` with `TRACE_HEADER_MULTI_READ` behavior to generate tracepoint code.

## Dependencies
It depends on `<linux/tracepoint.h>` and the kernel trace event macro system. Tracepoint users depend on generated `trace_ocfs2_*()` functions matching declarations in this header.

## Integration Points
- OCFS2 implementation files include this header and call generated trace functions at key state transitions.
- The trace subsystem exposes events under the OCFS2 trace system for ftrace/perf/debugging.
- `namei.c` directly uses many namei and orphan tracepoints from this file.
- Directory, quota, xattr, allocation, journal, recovery, and buffer I/O code integrate through their respective event blocks.

## Risks
- Tracepoint prototype changes require synchronized updates at every call site.
- Trace payloads must avoid unsafe pointer/string use; `__string` and `__assign_str` are used where names are copied into the trace record.
- Excessive or poorly placed tracepoints can add overhead on hot paths even when disabled, although the kernel tracepoint system minimizes this.
- Print formats must match field types to avoid misleading diagnostics or build warnings.

## Test/Build Signals
- Build signals include trace event generation success and all `trace_ocfs2_*()` call sites compiling with matching prototypes.
- Runtime signals include events appearing under the `ocfs2` trace system, enabling/disabling events without crashes, and meaningful trace output during mount, allocation, directory mutation, quota sync, recovery, and journaling tests.
