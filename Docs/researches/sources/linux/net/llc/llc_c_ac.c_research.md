# Research: sources/linux/net/llc/llc_c_ac.c

## Purpose
This file implements LLC type 2 connection-component actions executed by the LLC connection state machine. Actions send protocol data units, update sequence variables and flags, manage timers, signal user primitives, and process timer-generated events.

## Important APIs/data structures
Actions operate on `struct sock`, `struct llc_sock`, `struct sk_buff`, and `struct llc_conn_state_ev`. Important state includes `vS`, `vR`, `last_nr`, `retry_count`, `n2`, transmit window `k`, receive window `rw`, `remote_busy_flag`, `p_flag`, `s_flag`, `data_flag`, `cause_flag`, ACK aggregation fields, and queues such as `pdu_unack_q`. Timer callbacks include `llc_conn_pf_cycle_tmr_cb()`, `llc_conn_busy_tmr_cb()`, `llc_conn_ack_tmr_cb()`, and `llc_conn_rej_tmr_cb()`.

## Control flow
State-machine transitions call action functions after event matching. Primitive actions set indication or confirmation fields for connection, data, disconnect, and reset events. Send actions allocate or reuse skbs, initialize LLC PDU headers, build DISC/DM/FRMR/I/REJ/RNR/RR/SABME/UA frames, initialize MAC headers, and submit frames through `llc_conn_send_pdu()`. Sequence actions increment or reset `vS`/`vR`, update N(R), remove acknowledged PDUs, and restart ACK timers for remaining outstanding data. Flow-control actions set or clear remote busy state, adjust acknowledgment aggregation (`npta`), and change transmit window size.

Timer actions start and stop ACK, P, REJ, and busy timers. Timer callbacks allocate a synthetic event skb, lock the socket in bottom-half context, and either process the event immediately through `llc_conn_state_process()` or queue it to the socket backlog if userspace owns the socket. Reset/disconnect helpers clear protocol state through `llc_sk_reset()` or stop all timers.

## Dependencies
The file depends on LLC connection, SAP, state-machine, event, action, and PDU helpers; socket locking; skb allocation; timer APIs; jiffies; netdevice MAC header initialization; and lower LLC transmit routines.

## Integration points
`llc_c_st.c` references these action functions in state transition tables. `af_llc.c` triggers many primitive events through connect, send, shutdown, and close paths. Timer callbacks feed events back to the LLC connection state machine and wake socket waiters by clearing `p_flag` when appropriate.

## Risks
Many actions return `-ENOBUFS` on allocation failure, but some legacy-style actions return success even after lower helper failures, so callers must match existing state-machine expectations. skb ownership is subtle where actions reuse a data skb, take an extra reference, or free a newly allocated frame on MAC-header failure. Sequence/window arithmetic wraps modulo `LLC_2_SEQ_NBR_MODULO`; mistakes can acknowledge the wrong PDUs. Timer callbacks on closed connections are guarded but still warn, so teardown ordering matters.

## Test/build signals
Tests should cover all PDU send actions, MAC header failures, allocation failures, acknowledgment removal and data confirmation, remote busy set/clear, P/F cycle handling, retry-count transitions, timer expiry while socket is owned by userspace, reset cleanup, loopback handling, and transmit-window adjustment on RR/RNR/REJ.
