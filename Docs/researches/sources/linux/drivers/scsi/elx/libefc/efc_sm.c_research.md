# Research: sources/linux/drivers/scsi/elx/libefc/efc_sm.c

## Purpose
Implements the minimal synchronous state-machine framework used by domains and nports, and indirectly mirrored by node-specific transition helpers.

## Important APIs/Data Structures
- `efc_sm_post_event` invokes the current state's function pointer with an event and optional data.
- `efc_sm_transition` posts exit/reenter/enter events around a state pointer change.
- `efc_sm_event_name` maps `enum efc_sm_event` values to strings generated from `EFC_SM_EVENT_NAME`.

## Control Flow
Posting an event checks `ctx->current_state` and calls it directly. Transitioning to the same state posts `EFC_EVT_REENTER`; transitioning to a different state posts `EFC_EVT_EXIT` to the old state, updates `current_state`, then posts `EFC_EVT_ENTER` to the new state. There is no queueing, locking, or deferred execution in this framework.

## Dependencies
Depends on `efc.h` and `efc_sm.h`. Callers are responsible for serialization, which the listed code generally provides with `efc->lock` at callback/entry points.

## Integration Points
Domain and nport state machines use this framework directly. Nodes use a custom `efc_node_transition` wrapper in `efc_node.c` so they can track event depth, pending-frame replay, and deferred free while preserving the same enter/exit semantics.

## Risks
State handlers can recursively post events or transition, so callers must ensure object lifetime survives nested calls. `efc_sm_event_name` returns `event_name[evt]` for valid enum values but does not handle missing initializer entries specially; sparse names would return `NULL`.

## Test/Build Signals
Unit-style validation can use small fake state handlers to verify enter/exit/reenter order and invalid current-state handling. Runtime state traces in domain/nport/device flows are practical integration signals.
