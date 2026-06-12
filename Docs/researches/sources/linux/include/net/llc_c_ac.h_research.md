# Research: sources/linux/include/net/llc_c_ac.h

## Purpose
This header declares the action side of the LLC Type 2 connection state machine. It assigns numeric action IDs used by state tables and exposes action callbacks that mutate connection state, send control/data PDUs, manage timers, report indications/confirmations, update sequence variables, and handle busy/reject/reset/disconnect behavior.

## Important APIs/data structures
- `llc_conn_action_t` is the common action callback type: `int (*)(struct sock *sk, struct sk_buff *skb)`.
- Numeric `LLC_CONN_AC_*` constants identify state-machine actions such as connection indications, data indications, DISC/DM/FRMR/I/REJ/RNR/RR/SABME/UA sends, timer starts/stops, flag updates, retry updates, and sequence variable changes.
- Declared actions include `llc_conn_ac_conn_ind`, `llc_conn_ac_conn_confirm`, `llc_conn_ac_data_ind`, `llc_conn_ac_disc_ind`, `llc_conn_ac_rst_ind`, `llc_conn_ac_send_*`, `llc_conn_ac_start_*`, `llc_conn_ac_stop_*`, `llc_conn_ac_upd_nr_received`, `llc_conn_ac_set_*`, `llc_conn_disc`, `llc_conn_reset`, and acknowledgement/window adjustment helpers.
- Timer callbacks are `llc_conn_busy_tmr_cb`, `llc_conn_pf_cycle_tmr_cb`, `llc_conn_ack_tmr_cb`, and `llc_conn_rej_tmr_cb`.
- `llc_circular_between` handles LLC modulo sequence comparisons.

## Control flow
When the connection state processor selects a transition, it executes the transition's action array. These callbacks send PDUs, inform upper layers, start or stop timers, update `llc_sock` fields, and manage retry/window state. Timer callbacks synthesize timer-expiry events that return to the same state-machine pipeline.

## Dependencies
The header forward-declares `struct sock`, `struct sk_buff`, and `struct timer_list`, and includes only `linux/types.h`. Implementations depend on socket state from `llc_conn.h`, PDU builders from `llc_pdu.h`, primitive metadata from `llc_if.h`, and timer/sysctl values declared elsewhere.

## Integration points
`llc_c_st.h` consumes `llc_conn_action_t` and connects these functions to state table transitions. Connection event code in `llc_c_ev.h` qualifies input events before these actions execute. Socket lifecycle and PDU queues in `llc_conn.h` provide the state mutated by the actions.

## Risks
Action IDs and action function arrays must stay aligned with state-table definitions; missing or reordered entries can produce incorrect protocol behavior. The callbacks manipulate timers, queues, and sequence numbers, so failures around wraparound, retry limits, or concurrent socket teardown can cause stuck LLC2 sessions or use-after-free. Several functions encode protocol conditions in their names, making semantic drift between names, IDs, and implementation easy to miss.

## Test/build signals
Build signals are successful state-table initialization against all declared function prototypes. Runtime tests should exercise connection establishment, disconnect, reset, busy/clear-busy, reject recovery, retransmission, timer expiry, modulo sequence advancement, acknowledgement removal, and data indication/confirm paths.
