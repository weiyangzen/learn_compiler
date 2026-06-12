# Research: sources/linux/fs/smb/client/file.c

## Purpose

`file.c` implements the CIFS/SMB client file operation layer: open, close, reopen after reconnect, read/write dispatch through the netfs library, fsync/flush, byte-range locking, mmap setup, oplock break handling, and address-space operations. It is the bridge between Linux VFS file methods and SMB protocol operations exposed through `TCP_Server_Info->ops`.

## Important APIs/data structures

- `const struct netfs_request_ops cifs_req_ops` wires CIFS into the netfs read/write engine with request allocation, subrequest preparation, async issue, completion, writeback, and cache invalidation hooks.
- `struct cifsFileInfo` represents an open SMB handle and carries the FID, flags, refcount, owner pid/fsuid, tlink, deferred-close state, work items, lock list, and reconnect state.
- `struct cifsInodeInfo` is the inode-private state used for open handle lists, oplock/lease flags, lock lists, deferred close lists, and netfs inode state.
- `cifs_open()`, `cifs_close()`, `cifs_closedir()`, `cifsFileInfo_put()`, and `_cifsFileInfo_put()` manage VFS open/release lifetimes and server close behavior.
- `cifs_reopen_file()` and `cifs_reopen_persistent_handles()` recover invalid handles after reconnect and optionally push locks back to the server.
- `cifs_lock()`, `cifs_flock()`, `cifs_setlk()`, and related helpers implement POSIX/flock/mandatory lock translation and local lock caching.
- `cifs_file_write_iter()`, `cifs_strict_writev()`, `cifs_loose_read_iter()`, and `cifs_strict_readv()` choose buffered, unbuffered, strict-cache, and lock-aware I/O paths.
- `cifs_addr_ops` and `cifs_addr_ops_smallbuf` expose netfs folio, writeback, migration, invalidation, and optional swap operations to the page cache.

## Control flow

Open starts in `cifs_open()`: it obtains an xid and tree link, builds a full path, handles `O_DIRECT` operation tables and `O_TRUNC`, then tries to reuse a deferred/cached readable or writable handle with compatible flags. If no handle is reusable, it may try legacy POSIX open, otherwise builds NT create parameters in `cifs_nt_open()`, inserts a pending open to avoid missing lease breaks, and finalizes with `cifs_new_fileinfo()`. Successful opens call `fscache_use_cookie()` and invalidate fscache for direct writes.

Close starts in `cifs_close()`: it unuses the fscache cookie, then either schedules a deferred close when lease/cache-handle conditions permit or calls `_cifsFileInfo_put()`. The final put removes the handle from inode and tcon lists, optionally sends `close_getattr` or `close`, offloads retryable server-close failures to `serverclose_wq`, removes pending opens, waits/cancels oplock break work if needed, and frees private state on `fileinfo_put_wq` or inline.

Netfs read/write requests are prepared by `cifs_prepare_read()` and `cifs_prepare_write()`, which pick a channel, negotiate `rsize`/`wsize` if needed, acquire SMB credits, and set stream segment limits. `cifs_issue_read()` and `cifs_issue_write()` adjust credits, reopen invalid handles, then call protocol async read/write callbacks. Completion releases credits and xids through `cifs_free_subrequest()` and `cifs_write_subrequest_terminated()`.

Lock flow translates VFS lock flags in `cifs_read_flock()`, checks local conflicts against inode lock lists, optionally uses POSIX lock calls for legacy UNIX-capable servers, and otherwise sends mandatory lock/unlock requests through server callbacks. Reconnect paths call `cifs_relock_file()` and `cifs_push_locks()` to restore server-visible lock state.

Oplock break handling in `cifs_oplock_break()` waits for pending writers, downgrades local cache state, writes back and optionally invalidates cached pages, pushes locks if write caching is lost, closes deferred handles when handle caching is revoked, drops the file reference, and sends an oplock response unless the handle was already cancelled/closed.

## Dependencies

The file depends on VFS/page-cache headers, netfs helpers, fscache helpers, CIFS globals/prototypes/debugging, SMB2 protocol callbacks, unicode/path helpers, cached directory invalidation, SMB Direct parameters, and tracepoints. Most protocol-specific behavior is indirected through `server->ops` and `server->vals`, so SMB1/SMB2/SMB3 differences are kept outside this file except for conditional legacy POSIX code.

## Integration points

- VFS file operations call into `cifs_open`, `cifs_close`, read/write iterators, mmap prepare hooks, fsync/flush, and lock methods.
- Address-space operations are exported through `cifs_addr_ops` and `cifs_addr_ops_smallbuf` for inode mapping setup elsewhere.
- The netfs library calls `cifs_req_ops` to perform folio read, readahead, writeback, buffered writes, and unbuffered/direct I/O.
- FS-Cache integration occurs through `cifs_inode_cookie()`, `fscache_use_cookie()`, `cifs_fscache_unuse_inode_cookie()`, and invalidation on direct writes or stale data.
- Reconnect and tree-connection state use `cifs_mark_open_files_invalid()`, `cifs_reopen_persistent_handles()`, open handle lists, and cached-directory invalidation.
- Workqueues integrate deferred close, server-close retry, fileinfo final put, and oplock break handling.

## Risks

- Refcounting and list removal are delicate because open handles appear simultaneously on inode lists, tcon lists, pending-open lists, deferred-close lists, lock lists, and workqueue callbacks.
- Reopen paths cannot always flush or query fresh inode data without deadlocking or racing writeback, so stale size/attribute risks are explicitly managed.
- SMB credit accounting must return credits on every failure path; missed release would block further I/O.
- Cached handle reuse requires matching open flags and user identity on multiuser mounts; incorrect matching could bypass intended access or cache semantics.
- Lock caching and server lock pushing depend on `can_cache_brlcks`, oplock state, and legacy POSIX capability checks; mistakes can create local/server lock divergence.
- Direct I/O and strict-cache paths aggressively invalidate mappings to avoid stale reads, which is correct but performance-sensitive.

## Test/build signals

- Build signals include successful compilation with and without `CONFIG_CIFS_FSCACHE`, `CONFIG_CIFS_ALLOW_INSECURE_LEGACY`, and `CONFIG_CIFS_SMB_DIRECT`, because large sections are conditional.
- Runtime test signals should cover open/close reuse, deferred close expiry, reconnect with invalid handles, persistent handle reopen, fscache-enabled write-only opens, strict vs loose cache reads/writes, direct I/O invalidation, fsync/flush behavior, byte-range locks, flock/POSIX locks, mmap page-mkwrite, oplock breaks, and SMB swap activation rejection/acceptance.
- Tracepoints such as SMB3 open/close cache traces, rw credit traces, lock conflict traces, fsync/flush error traces, and netfs subrequest traces provide useful validation signals.
