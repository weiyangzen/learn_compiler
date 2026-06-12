# Research: sources/linux/fs/lockd/clntproc.c

## Purpose
This file implements client-side NLM RPC procedures for POSIX file locking: TEST, LOCK, UNLOCK, CANCEL, asynchronous replies, lock owner tracking, and reclaim. It coordinates local VFS lock state with remote lockd state.

## Important APIs/Data Structures
Key APIs are `nlmclnt_proc()`, `nlm_alloc_call()`, `nlmclnt_release_call()`, `nlm_async_call()`, `nlm_async_reply()`, `nlmclnt_reclaim()`, and `nlmclnt_next_cookie()`. Important structures are `struct nlm_rqst`, `struct nlm_args`, `struct nlm_res`, `struct nlm_lockowner`, and VFS `struct file_lock` with NFS private lock fields.

## Control Flow
`nlmclnt_proc()` allocates a call, initializes lockowner-private state, builds NLM lock arguments from the VFS lock, and dispatches based on fcntl command and lock type. `nlmclnt_call()` binds an RPC client, handles remote grace periods, maps transport errors, and retries after grace waits. `nlmclnt_lock()` first tests local VFS access, queues a block wait, sends the remote LOCK, waits or polls for GRANTED when blocked, cancels on interruption, and finally installs the local VFS lock if the server granted it. `nlmclnt_unlock()` removes the local VFS lock and sends async UNLOCK; cancel/unlock callbacks retry selected failures.

## Dependencies
The file depends on NFS credentials and file handles, lockd host APIs, client blocked-lock helpers from `clntlock.c`, SUNRPC sync/async task APIs, file locking APIs, freezer/signalling helpers, and lockd tracepoints.

## Integration Points
NFS lock operations call `nlmclnt_proc()` for `F_GETLK`, `F_SETLK`, and `F_SETLKW`. The RPC program/procedure tables from `clntxdr.c` and `clnt4xdr.c` encode the calls. `host.c` reboot handling and `clntlock.c` recovery paths call `nlmclnt_reclaim()` to reestablish granted locks.

## Risks
Local and remote lock state can diverge if RPC results are lost or VFS locking fails after a remote grant; the code logs a warning for that case. Blocking lock cancellation is inherently best effort and capped at three retries. Grace-period handling must distinguish reclaim requests from normal locks. Lockowner reference management is tied to `file_lock_operations` and must avoid leaks on all error paths.

## Test/Build Signals
Build coverage requires NFS client, SUNRPC, and lockd. Runtime signals include correct errno mapping for NLM statuses, `F_GETLK` conflict reporting with negative remote pid, blocking lock interruption/cancel behavior, async unlock retry during grace period, and successful reclaim after host state changes.
