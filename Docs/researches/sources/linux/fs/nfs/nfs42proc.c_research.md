# Research: sources/linux/fs/nfs/nfs42proc.c

## Purpose

This file implements the client-side procedure layer for NFSv4.2 features. It turns VFS-facing operations into NFS compound RPC calls for allocation, deallocation, zero range, server-side copy, copy notification, offload status/cancel, `SEEK_DATA`/`SEEK_HOLE`, pNFS layout statistics and layout errors, clone/remap, and RFC 8276 xattr procedures. It is the behavioral bridge between callers such as `nfs4file.c` and the XDR procedures described in `nfs42xdr.c`.

## Important APIs and Data Structures

- `nfs42_proc_allocate()`, `nfs42_proc_deallocate()`, and `nfs42_proc_zero_range()` implement NFSv4.2 space management and update page cache/inode metadata after successful RPCs.
- `nfs42_proc_copy()` and `nfs42_proc_copy_notify()` implement intra-server and inter-server server-side copy, including asynchronous copy completion, `CB_OFFLOAD` state, and fallback signaling.
- `nfs42_proc_llseek()` maps `SEEK_DATA` and `SEEK_HOLE` to the NFSv4.2 `SEEK` operation.
- `nfs42_proc_layoutstats_generic()` and `nfs42_proc_layouterror()` submit asynchronous pNFS telemetry/error RPCs.
- `nfs42_proc_clone()` implements server-side clone, used by remap/reflink-style VFS operations.
- `nfs42_proc_getxattr()`, `nfs42_proc_setxattr()`, `nfs42_proc_listxattrs()`, and `nfs42_proc_removexattr()` issue NFSv4.2 xattr RPCs and integrate with the xattr cache.
- Key structures include `nfs42_falloc_args/res`, `nfs42_copy_args/res`, `nfs42_offload_data`, `nfs42_layoutstat_data`, `nfs42_layouterror_data`, and NFS state identifiers (`nfs4_stateid`).

## Control Flow

Most exported operations use a wrapper pattern: acquire an `nfs_lock_context` or allocate procedure-specific state, build an `rpc_message` that selects `nfs4_procedures[NFSPROC4_CLNT_*]`, call a private `_nfs42_proc_*()` helper, then feed errors through `nfs4_handle_exception()` until recovery no longer requests retry.

Space operations call `_nfs42_proc_fallocate()` after `nfs_start_io_write()` and `nfs_sync_inode()`. The helper selects a write stateid, requests post-operation attributes, performs `nfs4_call_sync()`, then forces inode cache updates and clears capability bits if the server reports unsupported operations.

Copy flow is more complex. `_nfs42_proc_copy()` obtains read and write stateids, flushes source data, blocks direct I/O on the destination, sends `COPY`, handles synchronous verifier checks, waits for asynchronous completion via `handle_async_copy()`, optionally commits unstable writes, then invalidates destination page cache and metadata. `handle_async_copy()` joins callback state from `pending_cb_stateids`, waits for completion, polls `OFFLOAD_STATUS` on timeout, and sends `OFFLOAD_CANCEL` on signal or restart paths.

Layout statistics and layout error operations are asynchronous RPC tasks with `rpc_call_ops` prepare/done/release callbacks. Prepare callbacks snapshot the current layout stateid, done callbacks translate stale/bad stateid responses into pNFS layout invalidation or retry, and release callbacks drop inode/layout references and clear pending flags.

Xattr helpers allocate pages or convert input buffers into pages, call the matching NFSv4.2 procedure, update change attributes after mutating operations, and cache successful `GETXATTR` replies through `nfs4_xattr_cache_add()`.

## Dependencies

This file depends on the generic NFS client layer (`internal.h`, `linux/nfs_fs.h`), NFSv4 state/recovery APIs from `nfs4_fs.h`, operation structures from `nfs42.h`, pNFS layout helpers from `pnfs.h`, tracing in `nfs4trace.h`, RPC scheduling in SunRPC, and page-cache helpers from the VFS/MM layer. It assumes the XDR procedure table in `nfs42xdr.c` and `nfs4xdr.c` contains matching encoders/decoders for every `NFSPROC4_CLNT_*` slot it selects.

## Integration Points

- Called by `nfs4file.c` for copy, fallocate, llseek, and remap/clone support.
- Called by NFSv4.2 xattr handlers elsewhere in the NFS client for user xattr syscalls.
- Consumes `nfs4_set_rw_stateid()`, `nfs4_call_sync()`, and `nfs4_handle_exception()` declared in `nfs4_fs.h`.
- Updates server capability flags such as `NFS_CAP_COPY`, `NFS_CAP_SEEK`, `NFS_CAP_LAYOUTSTATS`, and xattr size/capability state.
- Publishes `nfs42_proc_layouterror()` via `EXPORT_SYMBOL_GPL()` for pNFS layout drivers.

## Risks

The highest risk is state and cache coherency. Copy/clone/fallocate operations change server data behind local page-cache state, so missed invalidation can expose stale data. Async server-side copy depends on callback state, polling fallback, cancellation, and source/destination state flags; races around callbacks or server reboot handling can produce partial-copy behavior. Capability clearing on unsupported replies is global to the server and must not hide transient recoverable errors. Layoutstats/layout-error callbacks compare stateids under inode locks and can trigger layout invalidation, so lock ordering and stale stateid checks are critical. Xattr procedures allocate pages and may cache replies even when the caller only probed length, so length bounds and page lifetime are important.

## Test/Build Signals

Build coverage requires `CONFIG_NFS_V4_2`; pNFS paths also depend on pNFS support. Useful runtime signals include tracepoints such as `trace_nfs4_copy`, `trace_nfs4_fallocate`, `trace_nfs4_layoutstats`, `trace_nfs4_layouterror`, and xattr tracepoints. Behavior should be exercised with NFSv4.2 mounts supporting copy, clone, sparse seek, fallocate/punch-hole/zero-range, pNFS layouts, and user xattrs, plus fallback paths when the server returns `NFS4ERR_NOTSUPP` or offload-specific errors.
