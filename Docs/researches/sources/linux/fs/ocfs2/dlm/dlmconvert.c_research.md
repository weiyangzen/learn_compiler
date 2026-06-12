# Research: sources/linux/fs/ocfs2/dlm/dlmconvert.c

## Purpose
`dlmconvert.c` implements OCFS2 DLM lock conversion, both when the current node is the lock resource master and when conversion must be requested from a remote master. It updates granted/converting queues, lock value block (LVB) transfer flags, AST reservation/release, and the `DLM_CONVERT_LOCK_MSG` network handler.

## Important APIs/Data Structures
- `dlmconvert_master()` is the local-master conversion entry used by `dlmlock()` for `LKM_CONVERT` when `res->owner == dlm->node_num`.
- `dlmconvert_remote()` queues a local secondary conversion and sends `DLM_CONVERT_LOCK_MSG` to `res->owner`.
- `__dlmconvert_master()` is the core queue decision routine. It requires `res->spinlock` on entry and returns with that lock still held.
- `dlm_revert_pending_convert()` moves a failed conversion back to `res->granted`, resets `ml.convert_type`, and clears LVB get/put flags.
- `dlm_convert_lock_handler()` receives remote conversion requests on the master node.
- Main structures are `struct dlm_ctxt`, `struct dlm_lock_resource`, `struct dlm_lock`, `struct dlm_lockstatus`, and `struct dlm_convert_lock`.

## Control Flow
Local conversion reserves an AST, marks `DLM_LOCK_RES_IN_PROGRESS`, and calls `__dlmconvert_master()`. The core routine rejects locks already converting or not on the grant queue, interprets `LKM_VALBLK` as either LVB put for EX holders or LVB get for PR/NL holders converting upward, and grants in place for downconverts or compatible upconverts.

If an upconvert conflicts with granted or already-converting locks, `LKM_NOQUEUE` returns `DLM_NOTQUEUED`; otherwise the lock moves from `granted` to `converting` with `ml.convert_type` set. Successful grants queue an AST and kick the DLM thread so grant/blocking work can continue.

Remote conversion first waits for resource in-progress state, rejects duplicate conversion, then moves the local lock to `res->converting`, sets `convert_pending`, and sends a convert message. On non-normal status it calls `dlm_revert_pending_convert()`. If the owner died and recovery already moved the lock back, it reports `DLM_RECOVERING` so `dlmlock()` retries.

The network handler validates domain state, name length, and mutually exclusive LVB flags, finds the lock on the master grant queue by cookie and node, applies any LVB payload request, then runs the same master conversion routine and queues AST/kick work as needed.

## Dependencies
- Lock mode compatibility and lock-resource helpers from `dlmcommon.h`, including `dlm_lock_compatible()`, `__dlm_wait_on_lockres()`, `__dlm_lockres_reserve_ast()`, `dlm_lockres_release_ast()`, `dlm_queue_ast()`, and `dlm_kick_thread()`.
- Network transport from `../cluster/tcp.h` via `o2net_send_message_vec()`.
- Domain lifetime/state helpers from other DLM files: `dlm_grab()`, `dlm_put()`, `dlm_domain_fully_joined()`, `dlm_lookup_lockres()`, `dlm_lockres_put()`, and `dlm_lock_put()`.
- Error/recovery helpers such as `dlm_is_host_down()`, `dlm_wait_for_node_death()`, `dlm_err_to_dlm_status()`, and `dlm_error()`.

## Integration Points
- `dlmlock.c` calls `dlmconvert_master()` and `dlmconvert_remote()` from the public `dlmlock()` convert path.
- `dlmdomain.c` registers `dlm_convert_lock_handler()` for `DLM_CONVERT_LOCK_MSG`.
- AST reservation ties conversion to migration safety in `dlmmaster.c`; conversions must release reserved ASTs when they do not queue one.
- Remote conversion interacts with recovery and migration through `DLM_RECOVERING`, `DLM_MIGRATING`, and `DLM_FORWARD` retry statuses.

## Risks
- `__dlmconvert_master()` has a strict locking contract: only it returns with `res->spinlock` held. Changing callers without preserving that contract can deadlock or unlock incorrectly.
- LVB flags are stateful on `lock->lksb`; failed conversions must clear `DLM_LKSB_GET_LVB` and `DLM_LKSB_PUT_LVB` or later conversions can transfer stale LVB data.
- Remote conversion has a race with owner death: `DLM_NORMAL` from the old owner does not guarantee the AST arrived, so `convert_pending` is used to detect retry requirements.
- Queue order is semantically important. Granted locks are moved to the tail after in-place conversion because a lock may carry an invalid LVB.

## Test/Build Signals
- Build signals: requires `CONFIG_OCFS2_FS_O2CB`-style DLM objects with network message structures from `dlmcommon.h`; compile should catch message-size and prototype drift.
- Runtime signals: convert tests should cover downconvert, compatible upconvert, blocked upconvert, `LKM_NOQUEUE`, EX LVB put, PR/NL LVB get, and owner-death retry.
- Debug signals: denied conversions dump the full lock resource through `__dlm_print_one_lock_resource()`, and unexpected remote statuses call `dlm_error()`.
