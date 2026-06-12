# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/notif-wait.c

## Purpose
`notif-wait.c` implements a small one-shot wait framework for firmware notifications. Driver code can register a stack-allocated wait entry for one or more command IDs, trigger firmware activity, and block until a matching notification arrives, the wait is aborted, or a timeout expires.

## Important APIs/data structures
- `iwl_notification_wait_init()` initializes the global wait list, spinlock, and waitqueue.
- `iwl_notification_wait()` scans registered waits for a received packet and marks matching entries triggered.
- `iwl_abort_notification_waits()` marks all waits aborted and wakes waiters.
- `iwl_init_notification_wait()` adds a wait entry.
- `iwl_remove_notification()` removes a wait entry.
- `iwl_wait_notification()` blocks and returns `0`, `-EIO`, or `-ETIMEDOUT`.

## Control flow
A caller initializes an `iwl_notification_wait`, adds it to the shared list with command IDs and an optional predicate callback, performs the action that should cause a firmware notification, and then calls `iwl_wait_notification()`. RX notification dispatch calls `iwl_notification_wait()` or the inline wrapper from the header; matching entries are marked triggered only if the optional callback accepts the packet. The wait path removes the entry before returning.

## Dependencies
- Linux waitqueues, spinlocks, lists, scheduler, and export symbols.
- RX packet command/group ID fields and command ID helpers from transport/command headers.

## Integration points
- `pnvm.c` waits for `PNVM_INIT_COMPLETE_NTFY` with this framework.
- Other firmware command flows can share the same notification wait list without owning their own waitqueue.
- RX dispatch code should call `iwl_notification_wait_notify()` from the header to both match and wake.

## Risks
- Wait entries are expected to be one-shot and often stack-allocated; failing to remove before stack unwind would leave dangling list nodes.
- The callback runs under `spin_lock_bh()`, so it must be fast and non-sleeping.
- `MAX_NOTIF_CMDS` truncation is warned and capped; callers requiring more IDs need redesign.
- Matching supports legacy default-group command IDs, which must remain compatible with command encoding.

## Test/build signals
- Tests should cover successful notification, predicate false then true, abort, timeout, and removal.
- Lockdep/sleep-in-atomic checks are useful for callbacks.
- Runtime PNVM load should complete within `MVM_UCODE_PNVM_TIMEOUT` when firmware responds.
