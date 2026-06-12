# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/notif-wait.h

## Purpose
`notif-wait.h` declares the notification wait framework and documents its one-shot usage pattern for firmware notification synchronization.

## Important APIs/data structures
- `struct iwl_notif_wait_data` owns the global wait list, spinlock, and waitqueue.
- `struct iwl_notification_wait` describes a single one-shot wait with a callback, callback data, up to `MAX_NOTIF_CMDS` command IDs, and triggered/aborted state.
- Inline helpers `iwl_notification_notify()` and `iwl_notification_wait_notify()` wake waiters after RX-side matching.
- Function prototypes include initialization, abort, add, wait, and remove operations.

## Control flow
Callers allocate a wait entry, call `iwl_init_notification_wait()`, cause firmware activity, and then call `iwl_wait_notification()`. RX handling passes packets through `iwl_notification_wait_notify()`, which marks matching entries and wakes the waitqueue only when at least one wait was triggered.

## Dependencies
- Linux waitqueue/list/spinlock facilities.
- `iwl-trans.h` for `struct iwl_rx_packet` and command ID helpers.

## Integration points
- Implemented by `notif-wait.c`.
- Used by PNVM loading and any firmware flow that needs to wait for asynchronous notifications.

## Risks
- The header documents stack allocation and one-shot semantics; multi-shot or heap-owned waits need framework changes.
- The sparse annotations `__acquires` and `__releases` describe logical wait-entry ownership and should stay aligned with implementation behavior.
- RX callers must use the notify path; otherwise waiters will remain blocked even if packets arrive.

## Test/build signals
- Compile should validate annotation usage and prototype agreement.
- Runtime tests should verify waiters wake only after matching commands or aborts, not for unrelated notifications.
