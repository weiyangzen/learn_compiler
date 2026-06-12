# Research: sources/linux/net/sctp/primitive.c

## Purpose

`primitive.c` defines SCTP ULP primitive wrappers that inject user-level operations into the SCTP state machine. These wrappers populate SCTP primitive events and call `sctp_do_sm()`.

## Important APIs/Data Structures

- `DECLARE_PRIMITIVE(name)` generates `sctp_primitive_<name>()` functions.
- Generated wrappers accept `struct net *net`, optional `struct sctp_association *asoc`, and an operation-specific `void *arg`.
- The wrappers build `SCTP_EVENT_T_PRIMITIVE` with `SCTP_ST_PRIMITIVE(SCTP_PRIMITIVE_<name>)`.
- Supported primitives in this file are `ASSOCIATE`, `SHUTDOWN`, `ABORT`, `SEND`, `REQUESTHEARTBEAT`, `ASCONF`, and `RECONF`.

## Control Flow

Each generated primitive function derives the current state from the association when present, otherwise `SCTP_STATE_CLOSED`. It derives the endpoint from `asoc->ep` when present. Then it calls `sctp_do_sm(net, SCTP_EVENT_T_PRIMITIVE, subtype, state, ep, asoc, arg, GFP_KERNEL)` and returns the state-machine result.

## Dependencies

The file depends on SCTP state-machine definitions from `net/sctp/sm.h` and SCTP core structures from `net/sctp/sctp.h`. It assumes the state machine implements actions for the generated primitive subtypes.

## Integration Points

- Called from socket-layer operations and SCTP upper-layer code when user actions need to become state-machine events.
- State-machine actions triggered by these primitives enqueue output through `outqueue.c`, allocate chunks/messages, and change association state.
- `SEND` is the user-data transmit entry into the state machine, while `ASSOCIATE`, `SHUTDOWN`, and `ABORT` drive lifecycle transitions.

## Risks

Because the macro hides the generated functions, changes to primitive event naming or state-machine subtype enums can break all wrappers at once. The wrappers use `GFP_KERNEL`, so callers must not use them in atomic contexts. Passing a NULL association intentionally maps to CLOSED state, but primitive handlers must be prepared for the corresponding NULL endpoint.

## Test/Build Signals

Build failures would usually surface as missing `SCTP_PRIMITIVE_*` enum values or state-machine subtype mismatches. Runtime tests should cover connect/associate, send, heartbeat request, graceful shutdown, abort, ADD-IP ASCONF, and RECONF operations and verify that state transitions and emitted chunks match expectations.
