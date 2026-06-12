# Research: sources/linux/include/net/llc_if.h

## Purpose
This header defines the interface between LLC and upper network-layer users. It names LLC primitives, primitive types, reset/disconnect/status reasons, and declares high-level APIs for establishing connections, sending data packets, and disconnecting.

## Important APIs/data structures
- Primitive constants include dataunit, connection, data, disconnect, reset, flowcontrol, disable, XID, TEST, SAP activation, and SAP deactivation.
- `LLC_IND` and `LLC_CONFIRM` identify indication/confirmation direction flags.
- Primitive type constants identify request, indication, response, and confirmation.
- Reason/status constants include remote/local reset, disconnect due to DM response, DISC command, ACK timer expiry, and statuses such as connected, disconnected, failed, impossible, received, remote busy, refuse, conflict, and reset done.
- Public APIs are `llc_establish_connection`, `llc_build_and_send_pkt`, and `llc_send_disc`.

## Control flow
Upper-layer code uses these constants when creating primitive events for LLC state machines. A connection request flows through `llc_establish_connection`, data uses `llc_build_and_send_pkt`, and disconnect uses `llc_send_disc`; those calls feed the connection state machine and eventually generate indication or confirmation status values.

## Dependencies
The header includes interface, ARP, LLC UAPI, Ethernet-device helpers, and `net/llc.h` for SAP/address definitions. It operates on `struct sock`, `struct sk_buff`, MAC addresses, and LSAP values.

## Integration points
`llc_c_ev.h` stores primitive and status fields in `struct llc_conn_state_ev` using these constants. Action code in `llc_c_ac.h` reports indications/confirmations with these values. `llc_conn.h` exposes connection socket state that the declared APIs operate on.

## Risks
These numeric constants are ABI-like within the LLC subsystem; mismatches between primitive/status values and state-table expectations will produce incorrect upper-layer notifications. `LLC_FLOWCONTROL_PRIM` is explicitly unsupported, so callers must not assume flow-control primitives are implemented.

## Test/build signals
Build signals include callers compiling against the primitive constants and APIs. Runtime signals should cover connection request/confirm, data request/confirm, disconnect request/confirm, reset status propagation, remote-busy/refuse/conflict statuses, and unsupported flow-control behavior.
