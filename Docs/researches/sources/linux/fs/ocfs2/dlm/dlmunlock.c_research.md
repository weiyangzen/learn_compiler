# Research: sources/linux/fs/ocfs2/dlm/dlmunlock.c

## Purpose

`dlmunlock.c` implements OCFS2 DLM unlock and cancel operations for both local-mastered and remote-mastered lock resources. It validates unlock flags, decides how a lock should move between DLM queues, optionally transfers LVB updates, sends remote unlock requests, invokes unlock ASTs, and kicks the DLM thread so later blocked or converting locks can be granted.

## Important APIs/Data Structures

- Public API: `dlmunlock()` is exported with `EXPORT_SYMBOL_GPL()` and accepts a `struct dlm_lockstatus`, unlock flags, an unlock AST callback, and callback data.
- Network handler: `dlm_unlock_lock_handler()` processes `DLM_UNLOCK_LOCK_MSG` on the lock-resource master.
- Shared core: `dlmunlock_common()` handles both local and remote unlock/cancel flows, using `master_node` to select behavior.
- Action flags: `DLM_UNLOCK_FREE_LOCK`, `DLM_UNLOCK_CALL_AST`, `DLM_UNLOCK_REMOVE_LOCK`, `DLM_UNLOCK_REGRANT_LOCK`, and `DLM_UNLOCK_CLEAR_CONVERT_TYPE` describe list/refcount/callback consequences.
- State helpers: `dlm_get_cancel_actions()`, `dlm_get_unlock_actions()`, `dlm_commit_pending_unlock()`, and `dlm_commit_pending_cancel()` encode queue transitions and recovery-time completion of pending operations.

## Control Flow

`dlmunlock()` validates arguments and flags, grabs references on the lock and lock resource, determines whether the local node is the current master, and calls either `dlmunlock_master()` or `dlmunlock_remote()`. If the status is `DLM_RECOVERING`, `DLM_MIGRATING`, `DLM_FORWARD`, or `DLM_NOLOCKMGR`, it sleeps briefly and retries because mastery or recovery state may change underneath the caller.

`dlmunlock_common()` first rejects unsafe unlock while an AST is pending, then waits or forwards if the lock resource is in progress. It rejects recovery/migration state, computes cancel or unlock actions based on the lock's queue, and handles final LVB updates. For remote-mastered resources it marks `cancel_pending` or `unlock_pending`, drops locks, sends `DLM_UNLOCK_LOCK_MSG`, then rechecks status and clears pending state. Successful actions remove the lock from queues, regrant canceled conversions back to granted, clear convert type, optionally free the lock, and request unlock AST delivery.

`dlm_send_remote_unlock_request()` packages the lock name, cookie, node id, flags, and optional LVB payload, then sends it to the owner. If the owner is discovered to be local due to migration it returns `DLM_FORWARD`; if the owner is down and already marked dead, it treats the unlock as complete so recovery can carry the updated state forward.

`dlm_unlock_lock_handler()` runs on the master. It validates message flags and name length, looks up the lock resource, confirms local mastery and stable state, finds the lock by node/cookie across granted, converting, and blocked queues, applies incoming LVB data when valid, and delegates to `dlmunlock_master()`. It then recalculates lockres usage and kicks the DLM thread.

## Dependencies

- Kernel primitives: spinlocks, lists, delayed sleeps, endian conversion, and kvec-based network payloads.
- DLM common state: lock resource queues, `struct dlm_lock`, `struct dlm_lockstatus`, LVB flags/data, lock modes, lock cookies, owner state, and recovery/migration flags.
- Networking: `o2net_send_message_vec()` for remote unlocks and DLM message identifiers/status conventions.
- Thread/recovery helpers: `dlm_kick_thread()`, `dlm_lockres_calc_usage()`, `__dlm_wait_on_lockres_flags()`, `dlm_commit_pending_unlock()`, and `dlm_commit_pending_cancel()` connect unlock completion with grants and recovery cleanup.

## Integration Points

- Called by higher-level DLM users through `dlmunlock()` and by recovery master election to release the special `$RECOVERY` lock.
- Remote unlocks integrate with the master-side message handler and depend on the same queue semantics used by the lock and convert paths.
- Recovery code calls the pending commit helpers when a node dies during a remote unlock or cancel, allowing the recovered state to represent the operation as completed.
- The DLM thread is kicked after successful unlocks so newly compatible blocked or converting locks can receive ASTs.

## Risks

- Unlock/cancel semantics depend on the lock being on the expected queue. Canceling a granted lock returns `DLM_CANCELGRANT`, while unlocking a non-granted lock returns `DLM_DENIED`; callers must handle both correctly.
- Remote master death is intentionally treated as success once the owner is known dead. This is correct for recovery handoff but risky if node-death detection is stale.
- LVB updates are allowed only for valid EX unlock paths; incorrect flag handling can lose or corrupt the lock value block.
- Pending AST and BAST handling is delicate. Freeing a lock before queued callbacks are flushed would cause use-after-free, so the file relies on extra references and AST wait queues.
- The retry loop in `dlmunlock()` has no explicit retry bound; persistent migration/recovery/forward status can stall the caller.

## Test/Build Signals

- Build coverage should include the DLM object set and validate prototypes for `dlmunlock()` and `dlm_unlock_lock_handler()`.
- Unit-style runtime scenarios should cover unlock of granted locks, cancel of blocked locks, cancel of converting locks, `DLM_CANCELGRANT`, invalid flags, invalid cookies, and LVB writeback.
- Cluster tests should force remote-master unlocks, master migration while unlocking, master death during unlock/cancel, and recovery replay of pending operations.
- Callback tests should verify unlock AST status, BAST flush before local-master unlock AST, and DLM thread wakeups that grant waiters after unlock.
