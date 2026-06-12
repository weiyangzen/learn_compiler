# Research: sources/linux/drivers/block/drbd/drbd_state.c

## Purpose
`drbd_state.c` is the central DRBD state-machine implementation for per-device and per-connection lifecycle changes. It validates requested transitions, sanitizes derived state, applies updates under the resource request lock, and schedules post-change work that can sleep. It also snapshots state-change deltas for notification and userspace event broadcasting.

## Important APIs/Data Structures
- `union drbd_state`: packed state value carrying role, peer role, connection state, local disk state, peer disk state, and suspension bits.
- `struct drbd_state_change`: variable-sized snapshot of old/new resource, connection, device, and peer-device state, built by `remember_old_state()` and completed by `remember_new_state()`.
- `drbd_change_state()`, `_drbd_request_state()`, `_drbd_set_state()`: layered entry points for immediate, ordered, and lock-held state transitions.
- `conn_request_state()` and `_conn_request_state()`: connection-wide analogs that fan a mask/value transition across all peer devices on a connection.
- Validation helpers: `is_valid_state()`, `is_valid_soft_transition()`, `is_valid_transition()`, `is_valid_conn_transition()`.
- Derivation helpers: `sanitize_state()`, `apply_mask_val()`, `conn_highest_*()`, `conn_lowest_*()`.
- Deferred work carriers: `struct after_state_chg_work` and `struct after_conn_state_chg_work`.

## Control Flow
- Device state requests enter through `drbd_request_state()` or `_drbd_request_state()`, which retry through transient states via `wait_event`.
- `drbd_req_state()` optionally serializes on `state_mutex`, may inhibit metadata I/O, computes `ns = sanitize_state(os, apply_mask_val(...))`, validates the transition, and may perform a cluster-wide handshake with `drbd_send_state_req()`.
- `_drbd_set_state()` is the commit point under `req_lock`: it sanitizes again, validates, logs the change, snapshots old state, updates `device->state` and resource suspension flags, records new state, wakes waiters, updates metadata flags, and queues `w_after_state_ch`.
- `after_state_ch()` runs in worker context and performs slow side effects: broadcasting notifications, userspace events, UUID updates, bitmap I/O, sync/verify start or cleanup, receiver thread stop/restart, disk detach progression, and metadata flushes.
- Connection-wide requests go through `_conn_request_state()`, which validates every peer device, optionally does a wire-level connection state request, applies the mask to every device via `conn_set_state()`, snapshots/broadcasts a combined state change, and queues `w_after_conn_state_ch`.
- Notification emission is split into `notify_*_state_change()` helpers and `broadcast_state_change()`, which only emits entries whose `[OLD]` and `[NEW]` differ.

## Dependencies
- Includes `drbd_int.h`, `drbd_protocol.h`, `drbd_req.h`, and `drbd_state_change.h`.
- Relies on kernel primitives heavily: spinlocks, mutexes, RCU, `wait_event*`, `kref`, timers, `idr`, completions, and slab allocation.
- Calls outward to networking/state propagation helpers such as `drbd_send_state()`, `drbd_send_state_req()`, `conn_send_state_req()`, and notification functions.
- Calls outward to metadata and bitmap helpers such as `drbd_md_sync()`, `drbd_md_mark_dirty()`, `drbd_queue_bitmap_io()`, `drbd_bm_write*()`, and UUID helpers.

## Integration Points
- Exposes the state transition API declared in `drbd_state.h`.
- Produces notification payloads matching the structures declared in `drbd_state_change.h`.
- Uses string conversion helpers from `drbd_strings.c` indirectly through `print_st_err()`, `drbd_pr_state_change()`, and connection/device logging.
- Coordinates with `drbd_worker.c` by queueing `after_state_ch` work onto `connection->sender_work` and by driving resync/verify transitions that the worker executes later.

## Risks
- The file mixes hard-state facts and soft administrative requests; incorrect flag use (`CS_HARD`, `CS_SERIALIZE`, `CS_WAIT_COMPLETE`, `CS_LOCAL_ONLY`) can bypass intended validation or deadlock avoidance.
- State derivation is implicit: `sanitize_state()` mutates requested state based on connection, fencing, and sync rules, so callers cannot assume `val` is what ultimately lands.
- Many paths depend on exact lock context comments being true, especially around `req_lock`, `state_mutex`, RCU iteration, and deferred work.
- State snapshots are sized by current device/connection counts; allocation failure drops notification detail even if the state transition itself succeeds.
- Side effects are intentionally split across immediate and deferred phases, so bugs can appear as ordering problems rather than direct transition failures.

## Test/Build Signals
- File-local logging is extensive: `drbd_err`, `drbd_warn`, `drbd_info`, and `drbd_alert` provide runtime validation signals for illegal transitions, sanitization side effects, resync/verify starts, and detach progression.
- Multiple `BUG_ON`/`D_ASSERT` style checks encode invariants around state and worker context.
- The file is compiled as part of the Linux DRBD driver and depends on a large set of DRBD internal symbols, so build success is primarily an integration signal rather than an isolated unit-test signal.
- Notification code and state snapshots provide observable integration signals for userspace listeners when transitions are applied correctly.
