# Research: sources/linux/fs/afs/flock.c

## Purpose
`flock.c` implements POSIX and BSD-style file locking for AFS. Since the AFS3 protocol only supports expiring whole-file server locks, the file emulates partial/local behavior with Linux VFS locks while coordinating server locks, lock extension, callback-based retry, and unlock deferral.

## Important APIs and data structures
- `afs_lock()` handles POSIX `fcntl` locks; `afs_flock()` handles BSD flock locks.
- `afs_lock_manager` runs delayed work for lock retry, extension, and release.
- `vnode->pending_locks`, `vnode->granted_locks`, `vnode->lock_state`, `lock_key`, and `lock_type` track local and server lock ownership.
- `afs_set_lock_operation`, `afs_extend_lock_operation`, and `afs_release_lock_operation` wrap server lock RPCs.
- `afs_lock_ops` keeps copied VFS lock records linked into vnode queues.

## Control flow
Set-lock validates vnode metadata and permissions, decides whether the requested range/type requires a server lock, and queues the lock locally. If a compatible server lock is already granted, the request may immediately proceed to VFS lock distribution. Otherwise it issues `FS.SetLock`; success grants compatible queued locks, `-EWOULDBLOCK` waits for callback or periodic retry, and hard failures reject matching pending waiters.

Unlock first fsyncs pending writes, then lets VFS remove local locks. When the last granted local lock is released, `afs_defer_unlock()` queues work to release the server lock outside the caller's signal context. `afs_lock_work()` releases locks, extends granted locks before timeout, retries waiters after callbacks/timeouts, or kills waiters when the vnode is deleted.

## Dependencies
This file depends on `internal.h`, VFS file-lock structures, key handling, workqueues, timers, AFS vnode state, permit checking, validation, and fileserver lock stubs in `fsclient.c`. It also uses `afs_fetch_status()` to answer `GETLK` when local records show no conflict.

## Integration points
`file.c` and `dir.c` expose `afs_lock`/`afs_flock` in file operations. `fsclient.c` calls `afs_lock_op_done()` when set/extend lock RPCs complete so extension timing starts from the server reply. Callback code calls `afs_lock_may_be_available()` when a callback break may indicate lock release by another client. Silly-delete marks `AFS_VNODE_LOCK_DELETED` before final unlink.

## Risks
AFS server locks expire, so extension failure can silently risk losing the server-side lock until retry succeeds. Partial locks can be local only depending on `flock_mode`, which may surprise callers expecting cross-client exclusion. Signal interruption after an RPC is dispatched can leave a server lock that must later expire or be cleaned. Queue handoff and copied VFS lock records must stay synchronized or granted locks may leak and prevent server unlock.

## Test/build signals
Build signals include VFS lock callbacks compiling against current `struct file_lock` fields. Runtime signals include full-file read/write locks across clients, partial lock behavior under each flock mode, lock extension every half timeout, cleanup on close/unlock, `GETLK` reporting server-held locks, and trace events for state transitions, grants, waits, and release failures.
