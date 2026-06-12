# Research: sources/linux/net/llc/llc_c_st.c

## Purpose
`llc_c_st.c` is the declarative LLC Type 2 connection state-transition table. It encodes the 802.2 connection state machine by wiring event predicates from the connection event module to ordered action lists from the connection action module, then exporting `llc_conn_state_table` for the runtime driver in `llc_conn.c`.

## Important APIs/data structures
- `struct llc_conn_state_trans` entries pair an event predicate, optional qualifier list, next state, and action list.
- `llc_conn_action_t` arrays define ordered side effects for each transition, such as sending SABME/DISC/RR/RNR/REJ/FRMR, starting or stopping timers, resetting variables, returning indications, and updating flags.
- `llc_conn_ev_qfyr_t` arrays add state-variable qualifications to broad event matches, for example P/F flag, local/remote busy, retry count, sequence validity, and receive-window conditions.
- `llc_conn_state_table[NBR_CONN_STATES]` maps every LLC connection state to its transition pointer array.
- Common transitions are shared by the normal, busy, reject, await, await-busy, and await-reject families through common transition arrays and sentinel entries.

## Control flow
The file itself does not execute packet logic; it builds tables consumed by `llc_conn_service()` in `llc_conn.c`. Runtime processing selects the current `llc_conn_state`, finds the offset for the event class, scans transition entries until an event predicate accepts the skb, checks all qualifiers, executes the transition action list in order, and then moves to the transition's next state unless the table specifies no state change. The table covers administrative setup, connection establishment, normal data transfer, local busy, reject recovery, poll/final await states, disconnect, reset, protocol error, and temporary states.

## Dependencies
The table depends on connection event predicates declared through `net/llc_c_ev.h`, action functions from `net/llc_c_ac.h`, state constants and transition structures from `net/llc_c_st.h`, and primitive constants from `net/llc_if.h`. It also references SAP-level declarations through `net/llc_sap.h` where connection actions need SAP context.

## Integration points
`llc_conn.c` reads `llc_conn_state_table` and builds an offset cache over these arrays with `llc_build_offset_table()`. Connection actions referenced here construct PDUs through `llc_pdu.c`, queue frames through the connection send path, manipulate timers initialized in `llc_conn.c`, and return indications or confirmations to upper LLC sockets. Event classifiers used here inspect incoming PDUs and primitive/timer events prepared by `llc_if.c`, `llc_conn.c`, and timer callbacks.

## Risks
The table is large and order-sensitive: event classes must remain grouped so `llc_build_offset_table()` and `llc_find_offset()` land on the correct category. Sentinel transitions must stay in place or scans can overrun. A wrong action order can start timers after teardown, acknowledge the wrong sequence number, or report socket state before variables are reset. The file uses several similarly named states and arrays, including await-reject spelling variants, which raises maintenance risk for mechanical edits.

## Test/build signals
Build signals are successful compilation of every referenced event, qualifier, action, state constant, and transition initializer. Runtime signals should cover connection establishment, data transfer with I-PDU acknowledgements, local busy/RNR paths, REJ recovery, poll/final timer paths, disconnect, reset, FRMR/error handling, retry exhaustion, and table-offset initialization. A focused regression should verify that each state has transition sentinels for primitive, simple/local-busy/init-pf-cycle, timer, and receive categories as expected by `llc_conn.c`.
