# Research: sources/linux/net/llc/llc_s_st.c

## Purpose
`llc_s_st.c` defines the SAP component state-transition table for LLC Type 1 connectionless service. It maps inactive and active SAP states to event predicates and SAP actions.

## Important APIs/data structures
- `llc_sap_state_trans_end` is the zeroed sentinel transition.
- `llc_sap_inactive_state_transitions` contains activation handling for inactive SAPs.
- `llc_sap_active_state_transitions` handles UNITDATA/UI, XID, TEST, and deactivation events.
- Action arrays reference `llc_sap_action_*` routines for reporting status, sending frames, and returning indications.
- `llc_sap_state_table[LLC_NR_SAP_STATES]` exports the two-state table.

## Control flow
`llc_sap.c` selects the current state entry, scans transition pointers until the sentinel, calls each event predicate, executes the selected transition's actions, and then assigns `sap->state` to the transition's next state. Inactive SAPs can transition to active on activation request. Active SAPs remain active for UI/XID/TEST send or receive events and move inactive on deactivation request.

## Dependencies
This file depends on SAP event predicates from `llc_s_ev.c`, SAP actions from `llc_s_ac.c`, SAP state structures/constants from `net/llc_s_st.h`, and primitive constants from `net/llc_if.h`.

## Integration points
`llc_sap.c` consumes `llc_sap_state_table` in the SAP state processor. `llc_input.c` directs SAP-destined UI/XID/TEST frames to `llc_sap_handler()`, which creates PDU events for this table. Upper-layer XID/TEST helpers create primitive events that flow through the same table.

## Risks
The transition array order is behaviorally relevant when multiple predicates could match. Sentinel entries must remain present. Action failure prevents the state assignment, so actions used for transmit paths can keep SAP state unchanged on allocation or MAC-header failures. The table only models two SAP states, so any new SAP state constants require updating the exported table size and processor assumptions.

## Test/build signals
Build signals include successful linkage of every SAP predicate/action referenced here. Runtime tests should cover inactive activation, active UI receive and UNITDATA send, XID command/request/response, TEST command/request/response, deactivation, and action-failure behavior.
