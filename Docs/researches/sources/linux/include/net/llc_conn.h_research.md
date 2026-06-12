# Research: sources/linux/include/net/llc_conn.h

## Purpose
This header defines the LLC Type 2 connection socket extension and connection-management API. It holds protocol state, timers, sequence variables, queues, addressing, device binding, and the public routines used to allocate, reset, process, transmit, resend, and free LLC connection sockets.

## Important APIs/data structures
- `struct llc_timer` wraps a kernel `timer_list` plus an expiration value.
- `struct llc_sock` embeds `struct sock` first, then LLC addressing, state, parent SAP, bound device and tracker, copied sequence, retry/window variables, ack/send flags, four LLC2 timers, send/receive sequence variables, protocol limits (`n1`, `n2`, `k`, `rw`), P/F/S/data/busy/cause flags, unacknowledged PDU queue, link number, temporary variables, failure flags, last received Nr, saved FRMR header, control-message flags, and device hash node.
- `llc_sk()` casts a generic socket to `struct llc_sock`.
- `llc_set_backlog_type` and `llc_backlog_type` store LLC backlog classification in the last byte of `skb->cb`.
- Socket lifecycle APIs are `llc_sk_alloc`, `llc_sk_stop_all_timers`, `llc_sk_free`, and `llc_sk_reset`.
- Connection APIs include `llc_conn_state_process`, `llc_conn_send_pdu`, `llc_conn_rtn_pdu`, resend helpers, `llc_conn_remove_acked_pdus`, `llc_lookup_established`, SAP socket add/remove, `llc_data_accept_state`, and `llc_build_offset_table`.

## Control flow
LLC sockets are allocated with embedded protocol state, associated with a SAP and device, and driven by `llc_conn_state_process`. State actions send PDUs through `llc_conn_send_pdu`, queue and remove unacknowledged I-PDUs, retransmit as command or response on timer/REJ conditions, and stop timers during teardown. Incoming frames and primitives may be queued in the socket backlog with a stored LLC event/packet type.

## Dependencies
The header includes timer support, `llc_if.h`, `net/sock.h`, and UAPI LLC address definitions from `linux/llc.h`. It refers to `struct llc_sap` from `llc.h`, `struct net_device`, `netdevice_tracker`, `struct sk_buff`, socket memory accounting, and kernel skb queues/hash nodes.

## Integration points
`llc.h` owns SAP registration and dispatch into connection handling. `llc_c_st.h`, `llc_c_ev.h`, and `llc_c_ac.h` define the state-machine logic that mutates `struct llc_sock`. PDU construction/parsing uses `llc_pdu.h`, and network-layer primitives use constants from `llc_if.h`.

## Risks
`struct sock` must remain the first member for safe casting. The header stores different control metadata in `skb->cb`, so backlog type must not collide with event structures used earlier in processing. Timer teardown must be synchronized correctly to avoid callbacks after socket free. Sequence variables are 7-bit modulo values and unacknowledged queue accounting must match PDU send/removal behavior.

## Test/build signals
Build signals include socket allocation/free code compiling with `struct llc_sock` layout and device tracking. Runtime signals should cover socket allocation/reset/free, timer start/stop teardown, connection state processing, backlog type preservation, established lookup by SAP/address/device/net namespace, unacknowledged PDU removal, retransmission, and data accept-state checks.
