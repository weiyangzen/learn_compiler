# Research: sources/linux/fs/nfs/nfstrace.c

## Purpose

`nfstrace.c` instantiates and exports selected NFS client tracepoints. It is the C file that defines `CREATE_TRACE_POINTS` before including `nfstrace.h`, causing the tracepoint declarations in the header to emit storage and tracepoint objects rather than only extern declarations.

## Important APIs and Data Structures

- `CREATE_TRACE_POINTS` switches the tracepoint header from declaration mode to definition mode.
- `nfstrace.h` contains the actual tracepoint definitions; this file includes it after setting `CREATE_TRACE_POINTS`.
- `EXPORT_TRACEPOINT_SYMBOL_GPL()` exports tracepoints for GPL-compatible kernel modules.
- Exported tracepoints are `nfs_fsync_enter`, `nfs_fsync_exit`, `nfs_xdr_status`, and `nfs_xdr_bad_filehandle`.

## Control Flow

This file has no runtime control flow of its own. Its behavior is compile-time and link-time: include dependencies are loaded, `CREATE_TRACE_POINTS` is defined, `nfstrace.h` materializes tracepoint definitions, and the selected tracepoint symbols are exported.

## Dependencies

- `<linux/nfs_fs.h>` provides NFS filesystem types used by the tracepoint header.
- `<linux/namei.h>` is included for path/name-related types referenced by tracing declarations.
- `internal.h` provides local NFS client internals needed by `nfstrace.h`.
- `nfstrace.h` is the main dependency and owns the tracepoint schemas.
- The kernel tracepoint infrastructure provides `CREATE_TRACE_POINTS` semantics and `EXPORT_TRACEPOINT_SYMBOL_GPL()`.

## Integration Points

- NFS client code that includes `nfstrace.h` can emit the tracepoints defined here without creating duplicate definitions.
- XDR paths use the exported status and bad-filehandle tracepoints to report protocol decode issues.
- Filesystem sync paths can emit `nfs_fsync_enter` and `nfs_fsync_exit`.
- GPL-compatible modules can reference the exported tracepoints if they need to observe or attach to these NFS client events.

## Risks

- Only one translation unit may define `CREATE_TRACE_POINTS` for `nfstrace.h`; adding it elsewhere would create duplicate tracepoint definitions.
- The include set must remain compatible with the types referenced in `nfstrace.h`; removing apparently unused includes can break tracepoint macro expansion.
- Exporting or renaming tracepoints changes the observability ABI used by in-kernel users and tracing tools.

## Test and Build Signals

- A successful NFS client build should produce tracepoint definitions without duplicate-symbol errors.
- Link-time checks should confirm the four `EXPORT_TRACEPOINT_SYMBOL_GPL()` symbols resolve.
- Runtime tracing can be validated by enabling the corresponding NFS trace events and exercising fsync and XDR error paths.
