# Research: sources/linux/include/net/llc_c_ev.h

## Purpose
This header declares LLC Type 2 connection state-machine events and event qualifiers. It defines how primitives, received PDUs, timers, local busy conditions, report-status events, and send-ack timers are represented in `skb->cb` and matched by state transitions.

## Important APIs/data structures
- Event type constants include simple, condition, primitive, PDU, ACK timer, P timer, REJ timer, busy timer, report status, and send-ack timer types.
- `LLC_CONN_EV_*` constants enumerate connection requests, data requests, disconnect/reset requests, bad PDUs, specific received I/S/U command/response variants, timer expirations, unexpected/invalid sequence cases, and transmit-buffer-full events.
- `LLC_CONN_EV_QFY_*` constants enumerate qualifiers over data flag, P flag, remote busy, retry count, S flag, and P/F cycle state.
- `struct llc_conn_state_ev` stores event metadata in `skb->cb`: type, primitive, primitive type, reason, status, indication primitive, and confirmation primitive.
- `llc_conn_ev(skb)` casts the skb control buffer to the event structure.
- Callback types are `llc_conn_ev_t` and `llc_conn_ev_qfyr_t`.
- The file declares event detector functions, qualifier functions, status-setting qualifier helpers, and `llc_conn_space`.

## Control flow
Incoming primitives, received PDUs, and timer callbacks populate `struct llc_conn_state_ev` in the skb control buffer. The connection state processor checks candidate transition event functions, then evaluates qualifier callbacks where present. Matching transitions then execute the action list declared through `llc_c_ac.h`.

## Dependencies
The header includes `net/sock.h` for `struct sock`, socket receive accounting, and atomic read access. It uses `struct sk_buff` and stores event metadata in the skb control buffer, sharing that space with other LLC helpers.

## Integration points
`llc_c_st.h` embeds `llc_conn_ev_t` and `llc_conn_ev_qfyr_t` in transition definitions. Action functions from `llc_c_ac.h` consume reason/status/primitive metadata set by these event and qualifier helpers. Socket receive-buffer pressure is integrated through `llc_conn_space`.

## Risks
Using `skb->cb` requires all producers and consumers to agree on layout and lifetime; overlap with other skb control-buffer users can corrupt event metadata. The event matrix is large and names encode exact P/F bit and sequence-number cases, so incomplete classification can send a valid frame down the wrong transition. `llc_conn_space` uses receive memory accounting and skb `truesize`; incorrect use can misclassify local busy conditions.

## Test/build signals
Build signals include all event and qualifier functions resolving in state tables. Runtime signals should cover primitive events, all timer-expiry events, received DISC/DM/FRMR/SABME/UA/I/RR/RNR/REJ classifications, invalid Ns/Nr cases, retry limit qualifiers, remote busy qualifiers, local receive-buffer-full behavior, and status values set for confirmations.
