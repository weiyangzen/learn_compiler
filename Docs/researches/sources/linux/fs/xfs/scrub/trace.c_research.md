# Research: sources/linux/fs/xfs/scrub/trace.c

## Purpose
This file instantiates the XFS scrub tracepoints declared in `trace.h` and provides a helper used by trace event assignments to report the filesystem block currently referenced by a btree cursor.

## Important APIs/data structures
`xchk_btree_cur_fsbno` accepts an `xfs_btree_cur` and level and returns a filesystem block number for the buffer at that level. For inode-rooted btrees, it returns the inode's filesystem block for the root level when no buffer is present. `CREATE_TRACE_POINTS` causes inclusion of `scrub/trace.h` to emit tracepoint definitions instead of declarations.

## Control flow
The helper first checks whether the requested level is below `bc_nlevels` and has an attached buffer; if so it converts the buffer disk address to an fsblock. If the level is the top inode-rooted btree level, it derives the fsblock from the inode number. Otherwise it returns `NULLFSBLOCK`. The file includes all type dependencies before including `trace.h` last so tracepoint macros can reference them.

## Dependencies
The file depends on XFS btree cursor layout, buffer address conversion, inode-to-fsblock conversion, and many scrub support types used by tracepoint payloads. It also depends on Linux tracepoint generation conventions.

## Integration points
All scrub and repair code that calls `trace_xchk_*`, `trace_xrep_*`, `trace_xfile_*`, or `trace_xfarray_*` relies on this translation unit to provide the tracepoint definitions. Btree trace events in `trace.h` use `xchk_btree_cur_fsbno`.

## Risks
The helper must not dereference absent cursor buffers or assume all btree roots have buffers. Include order matters: moving `CREATE_TRACE_POINTS` or `trace.h` earlier can break tracepoint generation or helper visibility.

## Test/build signals
Build success with tracing enabled is the primary signal. Runtime signals are functional `xfs_scrub` ftrace events and valid block numbers in btree-related trace output, including inode-rooted btrees.
