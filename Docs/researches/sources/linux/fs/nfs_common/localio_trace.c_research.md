# Research: sources/linux/fs/nfs_common/localio_trace.c

## Purpose
This file instantiates LOCALIO tracepoints declared in `localio_trace.h`.

## Important APIs/data structures
- `CREATE_TRACE_POINTS` causes tracepoint definitions to be emitted.
- The included `localio_trace.h` declares events for enabling and disabling LOCALIO clients.

## Control flow
There is no independent runtime control flow. Loading the object makes the tracepoint symbols available to callers in LOCALIO code.

## Dependencies
The file includes NFS filesystem and namei headers before defining tracepoints, then includes the local trace header. Its build rule adds `-I$(src)` so `TRACE_INCLUDE_PATH .` resolves correctly.

## Integration points
`nfs_common/Makefile` links this object into `nfs_localio.o`. `nfslocalio.c` emits `trace_nfs_localio_enable_client` and `trace_nfs_localio_disable_client`.

## Risks
Tracepoint instantiation files must define `CREATE_TRACE_POINTS` in only one compilation unit. Include-path mistakes can break generated trace headers.

## Test/build signals
Build signal is successful compilation when `CONFIG_NFS_COMMON_LOCALIO_SUPPORT` is enabled. Runtime signal is availability of `nfs_localio` trace events through ftrace/perf.
