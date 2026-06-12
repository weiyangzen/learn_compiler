# Research: sources/linux/fs/nfs_common/localio_trace.h

## Purpose
This header declares trace events for NFS LOCALIO client enable/disable transitions.

## Important APIs/data structures
- `TRACE_SYSTEM nfs_localio` names the trace subsystem.
- `DECLARE_EVENT_CLASS(nfs_local_client_event)` captures NFS protocol version and server hostname.
- `DEFINE_NFS_LOCAL_CLIENT_EVENT` defines `nfs_localio_enable_client` and `nfs_localio_disable_client`.

## Control flow
The header uses the standard Linux tracepoint pattern: declarations are guarded for multi-read, then `trace/define_trace.h` is included outside the guard to generate definitions when included by the instantiation C file.

## Dependencies
It depends on Linux tracepoint infrastructure and trace helper headers for filesystem, NFS, and SunRPC formatting. Event payloads require `struct nfs_client` fields `cl_hostname` and `rpc_ops->version`.

## Integration points
`localio_trace.c` instantiates these tracepoints. `nfslocalio.c` emits them when client LOCALIO status changes.

## Risks
Trace headers are sensitive to include guards, `TRACE_INCLUDE_PATH`, and `TRACE_INCLUDE_FILE`. Field selection must remain valid for `struct nfs_client`.

## Test/build signals
Build signal is generated tracepoint code for LOCALIO builds. Runtime signal is trace output containing `server=<hostname> NFSv<version>` for LOCALIO enable and disable events.
