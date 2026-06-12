# Research: sources/linux/net/llc/llc_c_ev.c

## Purpose
This file implements LLC type 2 connection state-machine event recognizers and event qualifiers. Each function tests one primitive, PDU shape, timer event, sequence condition, or state flag so the transition table can decide which actions to run.

## Important APIs/data structures
Event functions inspect `struct llc_conn_state_ev`, `struct llc_sock`, `struct llc_pdu_sn`, `struct llc_pdu_un`, and skb queues. Helpers include `llc_util_ns_inside_rx_window()` and `llc_util_nr_inside_tx_window()`. Qualifiers check `data_flag`, `p_flag`, `remote_busy_flag`, `retry_count`, `s_flag`, `cause_flag`, transmit-window occupancy, and set status values such as `LLC_STATUS_CONN`, `LLC_STATUS_DISC`, `LLC_STATUS_FAILED`, `LLC_STATUS_REMOTE_BUSY`, `LLC_STATUS_REFUSE`, `LLC_STATUS_CONFLICT`, and `LLC_STATUS_RESET_DONE`.

## Control flow
Primitive recognizers match connection, data, disconnect, reset, local-busy, and tx-buffer-full events. PDU recognizers match U frames such as DISC, DM, FRMR, SABME, and UA; I frames by command/response, P/F bit, expected or unexpected N(S); and S frames such as REJ, RNR, and RR by command/response and P/F bit. Invalid sequence recognizers detect N(S) or N(R) values inside the receive/transmit window but not equal to the expected edge. Timer recognizers match ACK, P, REJ, and busy timer events. Qualifiers then gate already-matched events on connection flags or set status fields before the transition proceeds.

## Dependencies
The file depends on LLC PDU decoding macros, LLC connection state definitions, transmit queue state, netdevice loopback flags, and `llc_circular_between()` from `llc_c_ac.c` for modular sequence comparisons.

## Integration points
`llc_c_st.c` uses these functions as transition-table predicates and qualifiers. PDU events originate from LLC packet handlers; primitive events originate from PF_LLC socket operations; timer events originate from callbacks in `llc_c_ac.c`.

## Risks
The return convention is inverted from many kernel predicates: `0` means matched/success and `1` means no match or qualifier failure. Sequence-window helpers return nonzero for invalid/outside cases, so predicate composition is easy to misread. Debug printing is enabled by the local `#if 1`, which may be noisy if invalid sequence paths are exercised heavily. Loopback skips transmit-window N(R) validation because loopback I frames are not queued the same way.

## Test/build signals
Tests should cover primitive matching, every U/I/S PDU recognizer, expected and unexpected sequence numbers, invalid N(S)/N(R), loopback behavior, timer events, qualifier success/failure for all flags and retry thresholds, and status-setting qualifiers. Build signals include successful linkage with the LLC state transition table.
