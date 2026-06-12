# Research: sources/linux/drivers/md/dm-vdo/admin-state.c

## Purpose

This file implements VDO's administrative state machine. It defines all admin state codes, validates which operations may start from which states, manages waiter completions, and provides helpers for load, drain, resume, and generic operations.

## Important APIs/Data Structures

- Static `struct admin_state_code` instances define named states and capability bits: normal, draining, loading, quiescing, quiescent, and operating.
- Exported state-code pointers include normal operation, generic operating, formatting, pre-loading, loading variants, recovery/rebuild states, saving/saved, scrubbing, stopping/stopped, suspending/suspended, suspended operation, and resuming.
- `get_next_state()` encodes legal transitions and the state to enter when an operation completes.
- `begin_operation()` starts an operation, stores an optional waiter, sets `next_state`, moves to the operation state, and optionally invokes an initiator callback.
- Public finish/start helpers include `vdo_start_operation_with_waiter()`, `vdo_finish_operation()`, `vdo_start_draining()`, `vdo_finish_draining_with_result()`, `vdo_start_loading()`, `vdo_finish_loading_with_result()`, `vdo_start_resuming()`, `vdo_finish_resuming_with_result()`, and `vdo_resume_if_quiescent()`.

## Control Flow

- Starting a generic operation first checks that the requested code has `operating=true`, then calls `begin_operation()`.
- `begin_operation()` rejects requests if the current state is already operating, if the transition is not allowed, or if a waiter is already present. On rejection it logs `VDO_INVALID_ADMIN_STATE` or `VDO_COMPONENT_BUSY` and continues the waiter with the error when supplied.
- Legal transition rules include: saving/suspending/stopping only from normal operation, pre-loading only from initialized, suspended operation only from suspended or saved while returning to the same quiescent state, and most other operations returning to normal operation.
- If an initiator callback is provided, `begin_operation()` marks `starting`, calls it, clears `starting`, and handles the case where the operation finished during initiation.
- `vdo_finish_operation()` only acts while the current state is operating. It records completion during initiator startup, sets waiter result, moves to `next_state` when not still starting, and launches the waiter completion.
- Drain/load/resume wrappers validate that the requested operation has the correct semantic bit or identity, then delegate to the generic start/finish machinery.
- `vdo_resume_if_quiescent()` directly transitions quiescent states back to normal operation.

## Dependencies

- `admin-state.h` for public structure definitions and inline state accessors.
- VDO completion APIs to set, launch, continue, and forget waiter completions.
- VDO logging, allocation-related utility headers, assertions, status codes, and basic VDO types.

## Integration Points

- `action-manager.c` embeds `struct admin_state` and calls `vdo_start_operation()`/`vdo_finish_operation()` around scheduled actions.
- VDO lifecycle code can use the specialized load, drain, and resume helpers to coordinate format/load/recover/rebuild/save/suspend/stop/resume workflows with asynchronous completions.
- State-code predicates in `admin-state.h` let I/O paths and administrative code decide whether new I/O may start, whether a component is quiescent, and whether an operation is in progress.

## Risks

- Transition rules are centralized in `get_next_state()`. Adding a new state or operation without updating this function can make operations impossible to start or return to the wrong state.
- Waiter ownership is delicate: only one waiter may be present, and finish paths must launch or continue it exactly once.
- Operations that finish inside their initiator rely on `starting` and `complete` flags to defer final transition until the initiator returns; changing this can race with callback execution.
- Rejection paths continue waiters with errors, so callers must not also finish those completions.
- The duplicated-looking `vdo_continue_completion(waiter, result);` in the rejection block is a notable review point because double continuation would be unsafe if both lines are reachable as written.

## Test/Build Signals

- Build signal: all exported state-code pointers and public functions must match `admin-state.h` declarations.
- Transition signal: tests should cover legal and illegal starts from normal, initialized, suspended, saved, quiescent, and already-operating states.
- Completion signal: waiter completions should receive success or failure once, including operations that complete during initiator callback execution.
- Semantic signal: drain, load, and resume helpers should reject operation codes that do not match their expected class and should report invalid-state status.
