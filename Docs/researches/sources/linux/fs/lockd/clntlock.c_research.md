# Research: sources/linux/fs/lockd/clntlock.c

## Purpose
This file manages client-side lockd lifecycle, blocked-lock waits, GRANTED callbacks, and lock reclaim after a remote server reboot. It is the client state machine glue around host setup and asynchronous recovery.

## Important APIs/Data Structures
Important APIs are `nlmclnt_init()`, `nlmclnt_done()`, `nlmclnt_prepare_block()`, `nlmclnt_rpc_clnt()`, `nlmclnt_queue_block()`, `nlmclnt_dequeue_block()`, `nlmclnt_wait()`, `nlmclnt_grant()`, and `nlmclnt_recovery()`. A global `nlm_blocked` list protected by `nlm_blocked_lock` tracks `struct nlm_wait` objects for blocking lock requests.

## Control Flow
`nlmclnt_init()` starts lockd for a net namespace, looks up or creates an `nlm_host`, binds an RPC client, installs caller operations, and returns the host. Blocking lock code queues an `nlm_wait` before sending the remote request so early GRANTED callbacks can find it. `nlmclnt_grant()` matches callback address, file handle, owner pid, and byte range, then updates status and wakes the waiter. `nlmclnt_recovery()` spawns a reclaimer thread that rebinds the host, moves granted locks to a reclaim list, retries `nlmclnt_reclaim()`, and wakes blocked waiters with grace-period status.

## Dependencies
The file depends on lockd host/cache APIs, NFS file handles, SUNRPC address comparison, service transport address lengths, kthreads, wait queues, and tracepoints.

## Integration Points
NFS client mount setup calls `nlmclnt_init()` and teardown calls `nlmclnt_done()`. `clntproc.c` uses the block queue helpers while performing blocking locks. Server reboot notifications from `host.c` invoke `nlmclnt_recovery()` for affected client hosts.

## Risks
Callback matching intentionally does not use cookies, so byte range, owner pid, address, and file handle consistency are critical. The reclaimer drops unreclaimed locks if killed, which avoids stale state but can lose remote lock protection. `nlmclnt_init()` must unwind `lockd_up()` on host or bind failure to avoid leaked service users.

## Test/Build Signals
Build signals include successful lockd client linkage with NFS and SUNRPC. Runtime signals include mount-time host creation, blocking lock wakeup by GRANTED callback, periodic polling when callbacks are lost, successful reclaim after simulated server reboot, and clean lockd reference release on unmount.
