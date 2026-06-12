# Research: sources/linux/drivers/android/binder/freeze.rs

## Purpose
This file implements Binder freeze notification support on the Rust driver side. It lets a process register interest in another node owner's frozen state, tracks duplicate listener edge cases, emits `BR_FROZEN_BINDER` and `BR_CLEAR_FREEZE_NOTIFICATION_DONE`, and coordinates these notifications with process freeze/unfreeze transitions in `process.rs`.

## Important APIs/Data Structures
- `FreezeCookie(u64)`: stable key used to match userspace registrations, completions, and clears.
- `FreezeListener`: per-cookie state stored in `ProcessNodeRefs.freeze_listeners`, including `last_is_frozen`, `is_pending`, `is_clearing`, and duplicate counters.
- `FreezeMessage`: queued work item implementing `DeliverToRead`; it is the actual mechanism used to deliver freeze-related BR commands to userspace.
- `Process::request_freeze_notif`, `freeze_notif_done`, `clear_freeze_notif`: ioctl-side entry points for `BC_REQUEST_FREEZE_NOTIFICATION`, `BC_FREEZE_NOTIFICATION_DONE`, and `BC_CLEAR_FREEZE_NOTIFICATION`.
- `Process::prepare_freeze_messages` and `FreezeMessages::send_messages`: batching helpers used by process freezing/unfreezing to notify all remote listeners.

## Control Flow
Userspace registers a listener by handle/cookie through `request_freeze_notif`. The method validates the handle, rejects conflicting duplicate cookies, asks the target `Node` to add the listening process into its `freeze_list`, records the listener in `freeze_listeners`, and queues an initial `FreezeMessage`.

When `FreezeMessage::do_work` runs, it looks up the listener by cookie and resolves one of three paths: complete a delayed clear, emit a clear completion after a pending clear, or send `BR_FROZEN_BINDER` if the target process's fully-frozen state changed. The message marks `is_pending` before returning so userspace must acknowledge with `BC_FREEZE_NOTIFICATION_DONE`.

`freeze_notif_done` clears the pending state and may immediately queue another `FreezeMessage` if a clear or state change arrived while the previous notification was outstanding. `clear_freeze_notif` marks the listener clearing, removes the process from the target node's listener list, detaches the handle-local cookie, and either queues an immediate clear-complete message or defers until the in-flight notification finishes.

During process freeze/unfreeze, `prepare_freeze_messages` scans local nodes, collects all recipient processes from each node's `freeze_list`, resolves their current cookies, preallocates message objects, and returns a batch for deferred send after state updates.

## Dependencies
- Uses `Node` methods `add_freeze_listener`, `remove_freeze_listener`, and `freeze_list`.
- Depends on `Process.node_refs` ownership of `freeze_listeners`.
- Reads `ProcessInner.is_frozen` through `node.owner.inner.lock()`.
- Uses Binder protocol constants and payload structs from `defs`.
- Uses the generic work-delivery machinery from `rust_binder_main.rs` (`DeliverToRead`, `BinderReturnWriter`, `DTRWrap`, `ListArc`).

## Integration Points
- Tied directly to process freeze state transitions in `Process::ioctl_freeze`.
- Extends per-handle metadata via `NodeRefInfo.freeze()` in `process.rs`.
- Shares the same work queue semantics as node refcount and death notifications, so ordering against other BR commands matters.
- Exposed to userspace through Binder command/reply codes rather than a separate file operation.

## Risks
- Duplicate listener handling is intentionally permissive only for same-node, already-clearing registrations; mistakes here would create cookie ambiguity.
- Notification ordering is stateful: `is_pending`, `is_clearing`, and duplicate counters must remain consistent across races between user acknowledgements and process freeze transitions.
- `prepare_freeze_messages` deliberately tolerates concurrent listener removal; this avoids hard failures but means some notifications may be dropped if registration disappears mid-scan.
- Removal during process exit relies on `FreezeListener::on_process_exit` and node-side cleanup; stale entries would leak remote listener state.

## Test/Build Signals
- Build signals are the `#[path = "freeze.rs"] mod freeze;` inclusion from `process.rs` and its use of Binder protocol structs/constants.
- Runtime signals should appear as correct `BR_FROZEN_BINDER` / `BR_CLEAR_FREEZE_NOTIFICATION_DONE` behavior when exercising `BINDER_FREEZE`, registration, completion, and clear paths.
- Useful regression targets are duplicate-cookie reuse, clear-while-pending, and unfreeze/freeze cycles with multiple listeners on the same node.
