# Research: sources/linux/drivers/scsi/elx/libefc/efc_node.h

## Purpose
Declares node-level helpers, common state handlers, event posting, frame handling, and inline utilities for remote FC node state machines.

## Important APIs/Data Structures
- Pause masks: `EFC_NODEDB_PAUSE_FABRIC_LOGIN`, `EFC_NODEDB_PAUSE_NAMESERVER`, and `EFC_NODEDB_PAUSE_NEW_NODES`.
- `efc_node_evt_set` tracks current/previous state names and events.
- `efc_node_hold_frames` and `efc_node_accept_frames` control per-node pending-frame queuing.
- `enum efc_node_enable` encodes local nport initiator/target enablement combined with remote node roles.
- Declares node allocation/free, attach, transition, post-event, shutdown wait states, ELS/NS request checks, pending processing, WWN helpers, and frame receive handlers.

## Control Flow
State handlers call `efc_node_evt_set` on entry/exit/event, hold frames while waiting for asynchronous work, and use `efc_node_transition` or `efc_node_post_event` to move through device/fabric states. Frame receive handlers convert FC frames into state-machine events.

## Dependencies
Includes FC name-server types and relies on libefc structures from `efclib.h`. It references FC reject payloads, state-machine events, and node/nport fields.

## Integration Points
Used by `efc_domain.c` for frame dispatch, `efc_device.c` and `efc_fabric.c` for node state transitions, `efc_els.c` for ELS IO list state, and `efclib.h` for SCSI completion entry points.

## Risks
Inline helpers directly mutate `struct efc_node` fields, so callers must already hold the appropriate lock or be inside serialized state-machine context. `efc_node_get_enable` encodes a bitfield whose enum ordering must remain synchronized with the function's bit layout.

## Test/Build Signals
Compile should validate all declared state functions and frame handlers. Runtime state logs should show correct current/previous state names, and shutdown tests should verify hold/accept frame behavior and empty-list detection.
