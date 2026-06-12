# Research: sources/linux/net/lapb/lapb_in.c

## Purpose
This file implements the LAPB receive-side state machine. It decodes incoming frames into `struct lapb_frame` data, dispatches by LAPB state, performs protocol transitions, acknowledges or rejects data, and notifies upper-layer callbacks.

## Important APIs/data structures
The main entry point is `lapb_data_input(struct lapb_cb *lapb, struct sk_buff *skb)`. Internal handlers cover `LAPB_STATE_0` disconnected, `STATE_1` awaiting connection, `STATE_2` awaiting release, `STATE_3` connected, and `STATE_4` frame reject. Important state fields include `vs`, `vr`, `va`, `condition`, `n2count`, `mode`, `window`, and stored `frmr_data`/`frmr_type`.

## Control flow
`lapb_data_input()` calls `lapb_decode()` and dispatches to the current state handler. Disconnected and awaiting states respond to SABM/SABME/DISC/UA/DM with UA, DM, connection confirmations, or disconnect notifications. Connected state handles reset commands, disconnects, supervisory RR/RNR/REJ frames, I frames, FRMR, and illegal frames; it validates N(R), manages peer busy/reject/ack-pending conditions, delivers in-sequence I-frame payloads, sends REJ or RR responses, and transitions to frame-reject state on protocol errors. Frame-reject state accepts a compatible SABM/SABME reset back to connected state or rejects incompatible resets.

## Dependencies
The receive state machine relies on helpers from `lapb_subr.c` for decode, queue management, N(R) validation, control and FRMR transmission; `lapb_out.c` for establishment and responses; `lapb_timer.c` for T1/T2 control; and upper callback wrappers in `lapb_iface.c`.

## Integration points
Incoming frames arrive through `lapb_data_received()` in `lapb_iface.c`. Successful I-frame delivery calls `lapb_data_indication()`, while connection and disconnection transitions call indication/confirmation callbacks. After each input, `lapb_kick()` attempts to send queued outbound I frames.

## Risks
The connected-state logic is sequence-number sensitive; incorrect modulus handling or N(R)/N(S) validation can corrupt retransmission state. `lapb_data_indication()` may report `NET_RX_DROP`, in which case protocol processing intentionally pauses to let the peer retransmit. Some branches consume the skb through upper delivery while most free it locally, so the `queued` flag must stay correct.

## Test/build signals
Tests should exercise SABM/SABME in normal and extended modes, DISC/UA/DM transitions, RR/RNR/REJ handling, in-order and out-of-order I frames, invalid N(R), FRMR generation, frame-reject recovery, and upper-layer receive drops. Build signals include cross-object resolution of all LAPB state-machine helpers.
