# Research: sources/linux/include/net/llc_s_ev.h

## Purpose
This header declares SAP component events for LLC Type 1 service state processing. It defines event types, specific SAP events, the skb control-buffer layout used to carry SAP event metadata, and event detector callbacks.

## Important APIs/data structures
- Event type constants distinguish simple, condition, primitive, PDU, ACK timer, and report-status events.
- SAP events include activation request, received UI, unitdata request, XID request, received XID command/response, TEST request, received TEST command/response, and deactivation request.
- `struct llc_sap_state_ev` stores primitive, primitive type, event type, reason, indication/confirmation flag, and source/destination LLC addresses.
- `llc_sap_ev(skb)` casts `skb->cb` to the SAP event structure.
- `llc_sap_ev_t` is the SAP event callback type.
- Declared callbacks classify activation, UI receive, unitdata request, XID request/receive, TEST request/receive, and deactivation.

## Control flow
SAP packet and primitive handlers populate `struct llc_sap_state_ev` in the skb control buffer. The SAP state table calls event detector functions to find a matching transition, then executes the transition action list from `llc_s_ac.h`.

## Dependencies
The header includes `linux/skbuff.h` for skb access and `net/llc.h` for `struct llc_addr`. It forward-declares `struct llc_sap`.

## Integration points
`llc_s_st.h` uses `llc_sap_ev_t` in transition records. SAP actions use the source/destination addresses and primitive metadata stored here to send responses or notify users. Receive dispatch from `llc.h` classifies Type 1 packets into these SAP events.

## Risks
Like connection events, SAP events are stored in `skb->cb`; any overlapping use must be coordinated. The source and destination LLC addresses are copied into the event structure, so incorrect decode or stale skb metadata can send management replies to the wrong SAP/MAC. Event IDs and state-table entries must remain synchronized.

## Test/build signals
Build signals include SAP transition tables compiling against every event prototype. Runtime tests should cover SAP activation/deactivation, UI receive and unitdata request, XID command/response handling, TEST command/response handling, and correctness of source/destination address propagation in event metadata.
