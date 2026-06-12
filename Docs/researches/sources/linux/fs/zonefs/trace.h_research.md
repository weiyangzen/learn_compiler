# Research: sources/linux/fs/zonefs/trace.h

## Purpose
This header defines zonefs tracepoints for zone management operations, direct append/write completion visibility, and iomap mapping decisions.

## Important APIs and Data Structures
- `TRACE_SYSTEM zonefs` names the trace subsystem.
- `TRACE_EVENT(zonefs_zone_mgmt)` records superblock device, derived inode number, request op, sector, and zone length.
- `TRACE_EVENT(zonefs_file_dio_append)` records inode, sector, write size, write-pointer offset, and return value.
- `TRACE_EVENT(zonefs_iomap_begin)` records mapped device, inode, address, offset, and length.

## Control Flow
There is no ordinary runtime control flow in the header. When included with `CREATE_TRACE_POINTS` in `super.c`, it emits tracepoint definitions; when included elsewhere, it provides tracepoint declarations. `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` point trace generation at the local `trace.h`.

## Dependencies
The header depends on Linux tracepoint infrastructure, block op string rendering, device major/minor helpers, and zonefs inode/superblock helpers. It relies on the Makefile local include path.

## Integration Points
`super.c` defines the tracepoints. `file.c` and `super.c` call trace helpers around zone management and iomap operations. Developers can inspect events through ftrace/perf/tracefs.

## Risks
Trace fields must remain consistent with the structures they inspect. The `zonefs_file_dio_append` event is defined here but this source subset does not show a call site in `file.c`, so consumers should verify current trace coverage before depending on it. Trace include path mistakes can break builds.

## Test and Build Signals
Build signals include successful tracepoint generation. Runtime signals are tracefs events under the zonefs subsystem while mounting, managing zones, and mapping I/O.
