# Research: sources/linux/fs/nfsd/trace.h

## Purpose
`trace.h` defines the Linux tracepoint surface for the in-kernel NFS server. It gives nfsd, export-cache, file-cache, NFSv4 state, callback, duplicate-reply-cache, COPY, pNFS, and VFS helper paths structured observability without embedding ad hoc logging in each implementation file.

## Important APIs/Data Structures
- `TRACE_SYSTEM nfsd`, `TRACE_INCLUDE_PATH .`, and `TRACE_INCLUDE_FILE trace` bind this header to the kernel trace-events generator.
- Event classes such as `nfsd_xdr_err_class`, `nfsd_dynthread_class`, `nfsd_io_class`, `nfsd_err_class`, `nfsd_stateid_class`, `nfsd_stid_class`, `nfsd_file_class`, `nfsd_file_gc_class`, `nfsd_cb_class`, `nfsd_copy_class`, and `nfsd_pnfs_class` define reusable field layouts for families of tracepoints.
- Event factory macros include `DEFINE_NFSD_XDR_ERR_EVENT`, `DEFINE_NFSD_DYNTHREAD_EVENT`, `DEFINE_NFSD_IO_EVENT`, `DEFINE_NFSD_ERR_EVENT`, `DEFINE_STATEID_EVENT`, `DEFINE_STATESEQID_EVENT`, `DEFINE_STID_EVENT`, `DEFINE_CLIENTID_EVENT`, `DEFINE_CLID_EVENT`, `DEFINE_NFSD_FILE_EVENT`, `DEFINE_NFSD_FILE_OPEN_EVENT`, `DEFINE_NFSD_FILE_GC_EVENT`, `DEFINE_NFSD_CB_EVENT`, `DEFINE_COPY_EVENT`, and related helpers.
- Flag display helpers such as `show_nfsd_may_flags`, `show_fs_file_type`, `show_stid_type`, `show_stid_status`, `show_nfs_slot_flags`, `show_nf_flags`, `show_drc_retval`, `show_cb_state`, `show_nfsd_authflavor`, and `show_nfsd_cb_opcode` convert bitfields and enums into readable trace output.
- VFS tracepoints near the end of the file cover `nfsd_vfs_setattr`, `nfsd_vfs_lookup`, `nfsd_vfs_create`, `nfsd_vfs_symlink`, `nfsd_vfs_link`, `nfsd_vfs_unlink`, `nfsd_vfs_rename`, `nfsd_vfs_readdir`, `nfsd_vfs_getattr`, and `nfsd_vfs_statfs`.

## Control Flow
The header is consumed by nfsd implementation files through generated `trace_nfsd_*` helpers. Each `TRACE_EVENT` or `DEFINE_EVENT` records arguments in `TP_PROTO`, stores stable fields in `TP_STRUCT__entry`, populates them in `TP_fast_assign`, and formats them in `TP_printk`. Shared classes keep call sites lightweight: implementation code emits simple trace calls while this file centralizes the field layout and formatting. Conditional events such as file-handle verification traces avoid producing records for uninteresting statuses.

## Dependencies
This file depends on kernel tracing macros and on nfsd data types passed to tracepoints, including `struct svc_rqst`, `struct svc_fh`, `struct svc_export`, `struct nfsd_file`, `stateid_t`, `clientid_t`, `struct nfs4_client`, `struct nfsd4_copy`, and pNFS-related structs. It also relies on constants from SUNRPC, NFS protocol headers, export flags, file-cache flags, state identifiers, and VFS type definitions.

## Integration Points
- `vfs.c` calls VFS and I/O tracepoints around lookup, setattr, create, read, write, commit, symlink, link, unlink, rename, and statfs paths.
- NFSv4 compound, state, callback, session, copy, and pNFS code use the state/callback/copy tracepoints to correlate protocol state with server-side actions.
- File-cache code uses the `nfsd_file_*` event set for cache acquisition, insertion, opening, close, and garbage-collection diagnostics.
- nfsctl and service-management code use the `nfsd_ctl_*`, dynamic-thread, grace-period, and export-cache events.

## Risks
- Tracepoint ABI stability matters: changing event names, field names, or field types can break scripts and production observability.
- Many tracepoints expose pointers, file-handle hashes, client IDs, paths, and names; formatting changes can affect privacy expectations and debugging tooling.
- This file references a wide set of nfsd internals, so type or enum changes elsewhere can surface as trace build failures.
- Incorrect `TP_fast_assign` lifetime handling for strings or network addresses would lead to misleading traces or unsafe memory access.

## Test/Build Signals
- Compile coverage comes from building nfsd with tracing enabled; trace headers are validated by the kernel trace-events generator.
- Useful runtime signals include enabling selected `/sys/kernel/tracing/events/nfsd/*` events and exercising NFS lookup, I/O, callback, and file-cache paths.
- Since several events are gated by configuration or call-site availability, broad coverage requires NFSv2/v3/v4, NFSv4.1 sessions, callbacks, COPY, and pNFS-capable builds.
