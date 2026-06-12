# Research: sources/linux/fs/lockd/svclock.c

## Purpose
`svclock.c` implements server-side NLM locking semantics, especially blocked lock requests and GRANTED callbacks. It bridges lockd RPC state (`nlm_block`, `nlm_rqst`, `nlm_cookie`) with VFS byte-range locking (`vfs_lock_file()`, `vfs_test_lock()`, `vfs_cancel_lock()`) and lock-manager callbacks (`lock_manager_operations`).

## Important APIs/Data Structures
The exported service APIs are `nlmsvc_lock()`, `nlmsvc_testlock()`, `nlmsvc_unlock()`, `nlmsvc_cancel_blocked()`, `nlmsvc_grant_reply()`, `nlmsvc_retry_blocked()`, `nlmsvc_traverse_blocks()`, `nlmsvc_locks_init_private()`, `nlmsvc_release_lockowner()`, `nlmsvc_put_lockowner()`, and `nlmsvc_lock_operations`.

Core data structures include the global blocked list `nlm_blocked`, protected by `nlm_blocked_lock`; per-file `file->f_blocks`; `struct nlm_block` with retry time, flags, VFS deferred request, file/host references, and RPC call; and `struct nlm_lockowner`, which gives remote NLM owners a refcounted VFS `flc_owner`.

## Control Flow
`nlmsvc_lock()` checks file lockability and grace/reclaim rules, creates or reuses an `nlm_block`, inserts it into the blocked list, and calls `vfs_lock_file()`. Immediate success removes the block and returns granted. `-EAGAIN` yields denied or blocked depending on wait/async capability. `FILE_LOCK_DEFERRED` stores an RPC cache deferral for later revisit. `-EDEADLK` maps to the internal deadlock status.

When VFS later notifies lockd through `.lm_notify` or `.lm_grant`, `nlmsvc_notify_blocked()` / `nlmsvc_grant_deferred()` move the block to the front and wake the service thread. `nlmsvc_retry_blocked()` processes due blocks. Blocking locks are retried by `nlmsvc_grant_blocked()`, which attempts the VFS lock again, marks the block granted, and sends `NLMPROC_GRANTED_MSG` asynchronously. `nlmsvc_grant_reply()` consumes the client's GRANTED_RES response and either retries, unlocks, or removes the block.

## Dependencies
This file depends on SUNRPC async client calls, lockd host/call allocation and release, VFS lock APIs, file-lock owner callbacks, timers from `svc.c` via `nlmsvc_retry`, and file bookkeeping from `svcsubs.c`. It uses `locks_copy_lock()`, `locks_delete_block()`, `locks_release_private()`, and `nlm_compare_locks()`.

## Integration Points
`nlmsvc_lock_operations` is assigned to NLM-created `struct file_lock` instances so the generic lock code can wake lockd when blockers clear or deferred locks complete. `nlmsvc_traverse_blocks()` is used by host/file cleanup to remove pending blocks. `nlmsvc_retry_blocked()` is called from the lockd thread's main loop and arms the global retry timer when the next blocked item is not yet due.

## Risks
The file is concurrency-sensitive. Blocks live on both a global retry list and a per-file list, with spinlock and file mutex interactions. Comments identify races around grant callback requeueing and warn that `.rpc_release` can call `nlmsvc_release_block()`, which grabs a mutex. Cookie matching is central to GRANTED_RES; duplicate or malformed cookies can affect block cleanup. VFS may mangle lock ranges, so grant retry preserves start/end manually.

## Test/Build Signals
Compile signals include `nlmsvc_lock_operations` matching `struct lock_manager_operations` and all blocked-lock symbols resolving from lockd. Runtime tests should cover immediate grant, conflict denial, blocking grant callback, cancellation before grant, GRANTED_RES denial, VFS deferred async locks, reclaim during grace, and cleanup through host invalidation. Watch for "unknown block", "unexpected error", and stuck retry timer behavior.
