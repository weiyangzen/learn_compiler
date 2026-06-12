# Research: sources/linux/fs/xfs/xfs_trace.c

## Purpose
`xfs_trace.c` instantiates the XFS tracepoint definitions. It includes the XFS type and helper declarations needed by trace event implementations, defines `CREATE_TRACE_POINTS`, and includes `xfs_trace.h` as the final step so trace events are emitted exactly once in the build.

## Important APIs/Data Structures
- `CREATE_TRACE_POINTS`: kernel tracepoint pattern that causes trace event storage and registration code to be generated from `xfs_trace.h`.
- Included XFS structures cover mount, group, inode, btree, allocation, bmap, attributes, transactions, log, quota, recovery, filestreams, fsmap, inode cache, AG reservations, realtime groups, zones, health, failure notification, and file I/O.
- Linux dependencies include `iomap` and `fserror` structures used by trace event prototypes.

## Control Flow
There is no ordinary runtime control flow in this file. At compile time, the include list makes helper types visible to trace event definitions, then `CREATE_TRACE_POINTS` changes `xfs_trace.h` from declarations into definitions. At runtime, call sites throughout XFS invoke tracepoint macros defined by `xfs_trace.h`.

## Dependencies
This file depends on `xfs_trace.h` and every included header needed to compile its trace event field encoders and helper expressions. The comment explicitly requires `xfs_trace.h` to be included last so helpers from earlier includes are available.

## Integration Points
All XFS files that call trace macros rely on this translation unit to provide the concrete tracepoint definitions. Examples from the listed subset include trace calls in `xfs_super.c` and `xfs_symlink.c`. Kernel tracing tools consume the generated tracepoints through the standard ftrace/perf tracepoint infrastructure.

## Risks
Including `xfs_trace.h` with `CREATE_TRACE_POINTS` in more than one translation unit would create duplicate definitions. Moving `xfs_trace.h` earlier can break trace event compilation if helper types are unavailable. Removing seemingly unused includes can break trace events whose generated code depends on types or inline helpers from those headers.

## Test/Build Signals
Build success is the main signal because this file compiles all trace event definitions. Runtime validation includes enabling XFS tracepoints via tracing infrastructure and exercising mount, symlink, transaction, allocation, log, and health paths to confirm trace records are emitted.
