# Research: sources/linux/include/net/sctp/sm.h

## Purpose
This header defines the SCTP state-machine function contract, state table entries, state-function prototypes, chunk builders, stream reset processors, dispatch entry points, timer event declarations, cookie unpacking, tag/TSN generation, and protocol sequence-number comparison helpers.

## Important APIs/data structures
- `enum sctp_disposition` reports state-function outcomes such as discard, consume, no memory, delete TCB, abort, violation, not implemented, error, or bug.
- `sctp_state_fn_t` is the state function signature, taking net, endpoint, association, event subtype, argument, and command sequence.
- `struct sctp_sm_table_entry` pairs a state function with a name.
- Large prototype groups cover chunk events, primitive events, other events, timeout events, chunk construction, ASCONF, AUTH, RECONF, FWDTSN, and stream reset handling.
- `sctp_do_sm()` is the main state-machine entry point.

## Control flow
Callers dispatch an event by passing event type, subtype, current state, endpoint/association, and event argument to `sctp_do_sm()`. The selected state function emits commands through `struct sctp_cmd_seq`; command execution then performs side effects. Inline helpers compute DATA payload length, compare wrapping TSNs/MIDs/SSNs/ADDIP serials, and verify SCTP verification tags for normal or T-bit ABORT/SHUTDOWN-COMPLETE cases.

## Dependencies
The header includes Linux core types and allocation headers, SCTP command definitions, and the base SCTP header. It depends heavily on `struct sctp_chunk`, `sctp_association`, `sctp_endpoint`, `sctp_transport`, `sctp_packet`, and UAPI chunk/parameter types.

## Integration points
It is the SCTP control-plane hub: input processing, primitive socket requests, timers, chunk creation, AUTH, ASCONF, PR-SCTP/FWDTSN, RE-CONFIG, and ULP event generation all meet at the state-machine contract.

## Risks
State table indexes must align with constants from `constants.h`. Verification tag handling is security-critical because it decides whether packets are accepted or silently discarded. Builder prototypes use many allocation contexts; wrong `gfp_t` can sleep in atomic paths or fail under pressure. Command sequences can overflow if state functions emit too many side effects.

## Test/build signals
Runtime signals include association establishment, simultaneous init, duplicate cookies, abort/shutdown handling, SACK/FWDTSN processing, AUTH chunks, ASCONF/RECONF flows, and all SCTP timers. Build signals include complete definitions for all state functions referenced by state tables.
