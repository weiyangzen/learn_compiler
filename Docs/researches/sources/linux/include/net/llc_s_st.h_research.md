# Research: sources/linux/include/net/llc_s_st.h

## Purpose
This header defines the SAP component state-machine table layout for LLC Type 1 service handling. It binds SAP event callbacks to next-state values and action arrays.

## Important APIs/data structures
- `LLC_NR_SAP_STATES` declares the SAP state table size as two states.
- `struct llc_sap_state_trans` contains an SAP event callback, next state, and SAP action array.
- `struct llc_sap_state` contains the current state and transition list pointer.
- `llc_sap_state_table` is the externally defined SAP state table.

## Control flow
The SAP state processor selects the current SAP state, scans transition entries, checks the event callback, changes the SAP state to the transition target, and executes action callbacks. With only two states, transitions primarily model inactive versus active SAP behavior.

## Dependencies
The header includes `linux/types.h`, `llc_s_ac.h` for action types, and `llc_s_ev.h` for event types. The actual table data and processor are defined elsewhere.

## Integration points
`struct llc_sap` from `llc.h` stores the current SAP state consumed by this table. `llc_sap_handler` dispatches received packets into SAP state processing, while action implementations send UI/XID/TEST frames or report indications.

## Risks
The table size is fixed at two states; adding states requires updating this constant and all table definitions. Transition arrays are pointer-based, so malformed or unterminated arrays can misdrive state processing. The header does not define a no-state-change sentinel, so SAP table semantics must be checked in the implementation.

## Test/build signals
Build signals include successful external definition of `llc_sap_state_table`. Runtime signals should cover activation from inactive state, deactivation from active state, active-state UI/XID/TEST handling, and rejection or status reporting for invalid events in each state.
