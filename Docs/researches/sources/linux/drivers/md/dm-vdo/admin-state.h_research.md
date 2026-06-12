# Research: sources/linux/drivers/md/dm-vdo/admin-state.h

## Purpose

This header defines the VDO administrative state model. It exposes state-code descriptors, the mutable `struct admin_state`, inline predicates for common state classes, and start/finish APIs for loading, draining, resuming, and generic operations.

## Important APIs/Data Structures

- `struct admin_state_code` names a state and marks semantic flags: `normal`, `draining`, `loading`, `quiescing`, `quiescent`, and `operating`.
- Exported `VDO_ADMIN_STATE_*` pointers represent normal operation, operating, format/load/recovery/rebuild/scrub states, save/stop/suspend states, quiescent saved/stopped/suspended states, suspended operation, and resume.
- `struct admin_state` stores current and next state codes, one waiter completion, and `starting`/`complete` flags for initiator callback races.
- `vdo_admin_initiator_fn` is the callback type used when an operation may begin.
- Inline helpers read/write current state and test state classes, including normal, suspending, saving, saved, draining, loading, resuming, clean load, quiescing, and quiescent.
- Public APIs start and finish loading, resuming, draining, and generic operations, with variants that report result status through waiter completions.

## Control Flow

- Components initialize or reset `struct admin_state` with `vdo_set_admin_state_code()`.
- Callers start operations through specialized helpers or `vdo_start_operation_with_waiter()`. The implementation validates the requested operation against current state and operation class.
- Asynchronous administrative work eventually calls the corresponding finish helper with success or error. The state machine advances to the recorded next state and notifies any waiter.
- `vdo_resume_if_quiescent()` is the direct path for returning quiescent states to normal operation when resume is allowed.

## Dependencies

- Includes VDO `completion.h` and `types.h` for `struct vdo_completion` and status-related types.
- Uses `READ_ONCE()` and `WRITE_ONCE()` for current-state access, relying on kernel compiler/barrier helpers from the broader include context.
- Implemented by `admin-state.c` and used by `action-manager.c` and other VDO lifecycle code.

## Integration Points

- Action managers and VDO components embed `struct admin_state` to serialize administrative operations.
- I/O admission and lifecycle code can use predicate helpers to distinguish normal, draining, loading, quiescing, and quiescent states.
- Waiter completions provide the handoff between synchronous operation requests and asynchronous component work.

## Risks

- State-code pointers are identity-tested by several inline helpers, so definitions in the implementation must remain stable singleton objects.
- The flags in `struct admin_state_code` drive admission checks; incorrect flag combinations can allow I/O during drain/quiesce or reject valid lifecycle operations.
- The header exposes `vdo_set_admin_state_code()` for initialization and internals; broad use outside those contexts can bypass transition validation.
- Callers must pair each successful start with the matching finish helper and must respect waiter completion ownership.

## Test/Build Signals

- Build signal: all extern state-code pointers must be defined exactly once by `admin-state.c`.
- API signal: inline predicates should classify each state according to its flag or identity, especially saved/suspended/quiescent and loading/recovery variants.
- Behavioral signal: lifecycle tests should verify start/finish pairs, waiter notification, invalid-state rejection, and resume from quiescent states.
