# Research: sources/linux/fs/ocfs2/dlm/dlmlock.c

## Purpose
`dlmlock.c` implements public lock acquisition and conversion plumbing for OCFS2 DLM. It allocates lock objects, generates cookies, grants or queues new locks at the master, sends remote create-lock requests, handles incoming create-lock messages, and dispatches convert requests through `dlmconvert.c`.

## Important APIs/Data Structures
- Slab lifecycle: `dlm_init_lock_cache()` and `dlm_destroy_lock_cache()`.
- Public lock API: `dlmlock()` is exported and handles both new lock requests and `LKM_CONVERT`.
- Lock object helpers: `dlm_new_lock()`, `dlm_lock_get()`, `dlm_lock_put()`, and `dlm_lock_attach_lockres()`.
- Remote handler: `dlm_create_lock_handler()` services `DLM_CREATE_LOCK_MSG`.
- Internal grant helpers: `dlm_can_grant_new_lock()`, `dlmlock_master()`, `dlmlock_remote()`, `dlm_send_remote_lock_request()`, and `dlm_revert_pending_lock()`.
- Main structures are `struct dlm_lock`, `struct dlm_lockstatus`, `struct dlm_lock_resource`, `struct dlm_create_lock`, and the lock cookie counter protected by `dlm_cookie_lock`.

## Control Flow
For new locks, `dlmlock()` validates mode, flags, name, and recovery-lock rules, allocates a lock and cookie, waits for recovery unless this is the recovery lock path, gets or masters the lock resource, attaches callbacks and lockstatus, then calls either `dlmlock_master()` or `dlmlock_remote()` depending on `res->owner`.

At the master, `dlmlock_master()` waits for resource availability, reserves an AST, and grants immediately if compatible with granted locks and pending conversions. Otherwise `LKM_NOQUEUE` returns `DLM_NOTQUEUED`; queueable locks go to `res->blocked`. Successful grants queue ASTs except for the special recovery lock.

Remote locking adds the lock to the local secondary blocked queue with `lock_pending`, sends `DLM_CREATE_LOCK_MSG`, then clears in-progress state. Failures revert the pending local queue entry; recovery-lock success is manually moved to `granted` because it has no AST delivery.

For conversions, `dlmlock()` verifies that callback and lockstatus arguments match the original lock, then calls `dlmconvert_master()` or `dlmconvert_remote()` and retries on recovery/migration/forward statuses.

## Dependencies
- `dlmconvert.h` for conversion paths.
- Lock-resource mastery from `dlmmaster.c`: `dlm_get_lock_resource()`, `dlm_lockres_*` ref/usage helpers, and `dlm_is_host_down()`.
- Domain and network helpers from `dlmdomain.c`/O2Net: `dlm_grab()`, `dlm_put()`, `dlm_domain_fully_joined()`, `o2net_send_message()`.
- AST/thread/recovery helpers from common DLM code: `dlm_queue_ast()`, `dlm_kick_thread()`, `dlm_wait_for_recovery()`, and recovery-lock checks.

## Integration Points
- Filesystem callers use exported `dlmlock()`.
- `dlmdomain.c` registers `dlm_create_lock_handler()` for remote lock creation.
- `dlmconvert.c` handles the convert branch but relies on lock objects and lockstatus invariants established here.
- `dlmmaster.c` owns lock-resource allocation/mastering and migration interactions used by the lock path.

## Risks
- `dlmlock()` mixes new-lock and convert behavior; error paths must avoid putting an existing convert lock while still releasing new locks on failure.
- Cookie generation reserves the top byte for node number and wraps the sequence when it would enter that byte; cookie consumers rely on this encoding.
- AST reservation in `dlmlock_master()` must be balanced on all grant/no-grant paths or migration can hang waiting for reserved ASTs.
- Remote lock failures intentionally avoid `dlm_lockres_calc_usage()` for most non-recovery errors to keep an unused remote lockres from being unhashed too early.
- Recovery lock behavior is special and bypasses normal AST paths; regressions there can block cluster recovery.

## Test/Build Signals
- Build signals: exported `dlmlock()` and handler prototypes must match network registration in `dlmdomain.c`.
- Lock tests should cover immediate grant, blocked queue, `LKM_NOQUEUE`, remote create, remote owner death, recovery-lock local/remote paths, invalid modes/flags/names, and conversion argument mismatch.
- Runtime debug signals include queue dumps from `dlm_print_one_lock_resource()` on stale/rejected remote lock states and lockstatus values returned to callers.
