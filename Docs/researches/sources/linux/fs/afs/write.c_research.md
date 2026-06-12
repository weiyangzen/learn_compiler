# Research: sources/linux/fs/afs/write.c

## Purpose
This file integrates AFS regular-file writeback with the kernel netfs write helpers. It selects suitable authentication keys for writeback, issues AFS/YFS StoreData operations for netfs write subrequests, handles retry on key failures, serializes writeback against validation/truncation, and supports fsync and mmap write faults.

## Important APIs/Data Structures
- `afs_prepare_write(struct netfs_io_subrequest *)` sets the per-stream maximum write size.
- `afs_issue_write(struct netfs_io_subrequest *)` queues a worker that sends StoreData.
- `afs_begin_writeback(struct netfs_io_request *)` selects an initial writeback key.
- `afs_retry_request(struct netfs_io_request *, struct netfs_io_stream *)` rotates keys after authentication failures.
- `afs_writepages()`, `afs_fsync()`, and `afs_page_mkwrite()` are VFS-facing writeback/sync/mmap hooks.
- `struct afs_wb_key` records cached authoring keys on a vnode; `wreq->netfs_priv` and `netfs_priv2` hold the active key and key record.

## Control Flow
When netfs starts writeback for a regular file, `afs_begin_writeback()` calls `afs_get_writeback_key()`. That function drops any previous key, walks the vnode's cached writeback-key list from either the previous record or the head, validates keys, and stores the first usable key in the netfs request. Old key records are released after the lock is dropped.

Each subrequest is queued to `system_dfl_wq`. The worker allocates an AFS operation using the selected key and volume, binds the vnode, sets mutation flags and StoreData position/size, assigns AFS/YFS StoreData operation callbacks, points the operation at the subrequest iterator, sets the intended remote size and mtime, waits for completion, and terminates the netfs subrequest with either an error or the transferred length. Authentication errors mark the subrequest for retry if another key record remains.

Successful StoreData commits vnode status, prunes unused writeback keys, updates store counters, and records stored bytes. `afs_retry_request()` ignores read origins and rotates keys only for permission/key errors. `afs_writepages()` takes `validate_lock` read-side, blocking fully for sync writeback and opportunistically for background writeback to avoid races with setattr truncation. `afs_fsync()` validates with the file key before waiting on dirty pages; `afs_page_mkwrite()` validates before delegating to netfs.

## Dependencies
This code depends on the netfs writeback API, AFS operation machinery, AFS/YFS StoreData RPC implementations, key validation and refcounting, vnode locks/state, pagecache writeback tags, inode mtime helpers, and kernel workqueues.

## Integration Points
AFS inode/file operations call these hooks for buffered writeback, fsync, and mmap write faults. `afs_fs_store_data` and `yfs_fs_store_data` provide protocol-specific RPCs selected by server capabilities. Key caching is populated by write-authoring paths elsewhere and pruned here after writeback completes.

## Risks
Key rotation assumes the cached key list remains ordered and reference-counted correctly. The worker currently sets `NETFS_SREQ_MADE_PROGRESS` on success and terminates with `subreq->len`, so mismatched transferred accounting would be serious. Writeback/truncate serialization relies on consistent use of `validate_lock` outside this file. Background writeback can skip if it cannot take the lock, delaying dirty-page writeout. Operation allocation failures are reported as retryable `-EAGAIN`.

## Test/Build Signals
Build signals include AFS plus netfs writeback API compatibility. Runtime validation should cover writes using valid keys, expired/revoked keys with retry to another key, no-key failures, sync/background writepages under concurrent truncate, fsync after validation failure, mmap write faults, and StoreData success updating vnode status and store byte counters.
