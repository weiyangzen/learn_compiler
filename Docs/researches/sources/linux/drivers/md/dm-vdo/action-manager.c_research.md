# Research: sources/linux/drivers/md/dm-vdo/action-manager.c

## Purpose

This file implements VDO's `action_manager`, a small scheduler for administrative actions that must run as a preamble on an initiator thread, optionally visit each zone on that zone's thread, then run a conclusion back on the initiator thread. It serializes actions against an embedded admin state and permits at most one pending action.

## Important APIs/Data Structures

- `struct action` stores one scheduled action: in-use flag, admin operation code, preamble callback, per-zone callback, conclusion callback, parent completion, action-specific context, and next slot pointer.
- `struct action_manager` owns a VDO completion, embedded `struct admin_state`, two `struct action` slots, the current action pointer, zone count, default scheduler, zone-thread getter, initiator thread id, opaque manager context, and current zone index.
- `vdo_make_action_manager()` allocates and initializes a manager with two rotating action slots and `VDO_ADMIN_STATE_NORMAL_OPERATION`.
- `vdo_schedule_action()`, `vdo_schedule_operation()`, and `vdo_schedule_operation_with_context()` enqueue work and launch immediately if the manager is idle.
- `vdo_get_current_manager_operation()` and `vdo_get_current_action_context()` expose current state and action-specific context.
- Internal defaults `no_preamble`, `no_conclusion`, and `no_default_action` fill omitted callbacks.

## Control Flow

- Construction allocates the manager with `vdo_allocate()`, initializes scheduler and thread-getter fields, links the two action slots as a ring, sets normal admin state, and initializes the completion as `VDO_ACTION_COMPLETION`.
- Scheduling asserts the caller is on the initiator thread, chooses the current free slot or the next free pending slot, rejects a third action with `VDO_COMPONENT_BUSY`, fills missing callbacks with no-op defaults, and launches immediately if the chosen slot is current.
- Launching starts the requested admin operation through `vdo_start_operation()`. If the state machine rejects it, the parent completion receives the error and only the no-op conclusion path runs.
- When a zone action exists, the manager prepares its completion to run `apply_to_zone()` on the first zone thread after the preamble. `apply_to_zone()` advances `acting_zone`, requeues to the next zone thread or the initiator-thread conclusion, and invokes the zone callback.
- If the preamble fails, `handle_preamble_error()` skips zone actions and routes to conclusion while preserving the error on the parent completion.
- `finish_action_callback()` copies the current action, marks its slot free, advances to the next slot, checks for an already pending or default-scheduled action before running callbacks that might free the manager, runs the conclusion, finishes the admin operation, continues the parent completion, and launches the next action when present.

## Dependencies

- `admin-state.h` for operation codes and admin-state transitions.
- VDO completion APIs for typed completions, requeueing, preserving results, parent completions, and thread-aware callback dispatch.
- VDO allocation and assertion helpers from `memory-alloc.h` and `permassert.h`.
- `status-codes.h`, `types.h`, and `vdo.h` for `VDO_SUCCESS`, `VDO_COMPONENT_BUSY`, zone/thread types, and completion initialization context.

## Integration Points

- Multi-zone VDO components can use this manager to apply operations consistently across logical or physical zones while respecting per-zone thread affinity.
- The embedded admin state prevents overlapping administrative operations and lets callers query current operation status.
- Default scheduling allows a component to automatically enqueue follow-up background work after an action finishes if no explicit pending action exists.
- Parent completions integrate action completion into larger VDO asynchronous workflows.

## Risks

- Only two action slots exist. A third concurrent schedule attempt fails with `VDO_COMPONENT_BUSY`, so callers need retry or backpressure behavior.
- Scheduling must happen on the initiator thread; violating thread affinity is logged by assertions and can break completion ordering.
- The manager deliberately checks for next work before running conclusion or parent completion because those callbacks may free the manager. Reordering that logic risks use-after-free.
- Preamble errors skip zone callbacks but still run conclusion, so conclusion functions must tolerate partial setup.
- Zone count and thread getter must be valid; otherwise `apply_to_zone()` can requeue to the wrong thread or iterate incorrectly.

## Test/Build Signals

- Build signal: must compile with VDO completion, admin-state, allocator, assertion, and status-code symbols.
- Scheduling signal: tests should cover immediate action launch, one pending action, third-action busy rejection, default scheduler invocation, and no-op callback substitution.
- Threading signal: actions should run preamble/conclusion on the initiator thread and zone callbacks on each zone's reported thread in order.
- Failure signal: invalid admin state, preamble completion error, zone callback error propagation through parent completion, and manager-freeing parent callbacks should not corrupt action-slot state.
