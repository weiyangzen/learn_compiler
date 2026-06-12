# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_span.h

## Purpose
`prestera_span.h` declares the Prestera SPAN/mirroring API used by flow and ACL offload code. It exposes lifecycle and rule binding functions while hiding the span entry cache implementation.

## Important APIs and Data Structures
- `PRESTERA_SPAN_INVALID_ID` is the sentinel for a binding with no active mirror session.
- Forward declarations cover `struct prestera_port`, `struct prestera_switch`, and `struct prestera_flow_block_binding`.
- `prestera_span_init()` and `prestera_span_fini()` manage switch-level span state.
- `prestera_span_rule_add()` binds a flow block to mirror traffic toward a destination port, with an ingress/egress direction flag.
- `prestera_span_rule_del()` removes the mirror binding for the supplied direction.

## Control Flow
The intended flow is switch-level initialization, then zero or more add/delete operations tied to flow block binding lifetime, then switch-level finalization after all rules have been removed.

## Dependencies
- Includes `<net/pkt_cls.h>` for classifier-related types used by flow offload paths.
- Implemented by `prestera_span.c`.
- Depends on Prestera switch, port, and flow binding definitions supplied by other Prestera headers.

## Integration Points
- Flow rule offload code uses this header to translate mirror actions to hardware SPAN sessions.
- The binding object stores the active span ID, so caller initialization and cleanup of that field must agree with `PRESTERA_SPAN_INVALID_ID`.
- Direction is passed as a boolean `ingress`, which must match hardware bind/unbind semantics.

## Risks
- The invalid ID macro is signed but hardware IDs are byte-sized in the implementation, so type mismatches can hide sentinel bugs.
- The API does not expose a query operation; callers must track state through `binding->span_id`.
- No locking contract is documented in the header.

## Test and Build Signals
- Build users should compile with only forward declarations from this header and full definitions in implementation units.
- Flow offload tests should verify add/delete paths for ingress and egress mirror rules.
- Cleanup tests should confirm `prestera_span_fini()` sees an empty entry list after all rules are removed.
