# Research: sources/linux/net/llc/llc_s_ev.c

## Purpose
`llc_s_ev.c` contains event predicates for the SAP component state machine. Each function determines whether the current skb event matches a specific SAP primitive or received U-format PDU.

## Important APIs/data structures
- Primitive predicates: activation request, deactivation request, UNITDATA request, XID request, and TEST request.
- PDU predicates: received UI command, XID command, XID response, TEST command, and TEST response.
- Each predicate reads `struct llc_sap_state_ev` from skb control storage and, for receive events, inspects `struct llc_pdu_un` fields through PDU macros.

## Control flow
`llc_sap_next_state()` calls these predicates while scanning the transition list for the current SAP state. The convention is inverted from boolean truth: a matching event returns `0`, while a non-match returns `1`. Primitive predicates match event type, primitive, and primitive type. PDU predicates require a PDU event, command or response direction, U-format type, and the expected UI/XID/TEST opcode.

## Dependencies
The file depends on socket/skb definitions, LLC interface primitive constants, SAP event definitions, and LLC PDU macros for command/response and U-PDU classification.

## Integration points
`llc_s_st.c` stores these predicates in transition entries. `llc_sap.c` prepares SAP event metadata for primitive send requests and received PDUs. `llc_s_ac.c` actions run only after one of these predicates selects a transition.

## Risks
Returning `0` for match is easy to invert accidentally. PDU predicates assume the skb network header already points at a complete LLC U header, which is guaranteed by the receive path but not revalidated here. Command/response matching depends on the SSAP command/response bit and the U opcode macros being used consistently.

## Test/build signals
Build signals include all predicate symbols resolving from the SAP state table. Runtime tests should verify every primitive and PDU predicate both matches and rejects appropriate events, especially XID/TEST command versus response, malformed event types, and UI command classification.
