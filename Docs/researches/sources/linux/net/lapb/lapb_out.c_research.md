# Research: sources/linux/net/lapb/lapb_out.c

## Purpose
This file implements LAPB output flow control and frame transmission helpers. It sends I frames from the write queue subject to the transmit window and peer busy state, builds LAPB address/control headers, starts establishment, and emits RR responses.

## Important APIs/data structures
Key functions include `lapb_kick()`, `lapb_transmit_buffer()`, `lapb_establish_data_link()`, `lapb_enquiry_response()`, `lapb_timeout_response()`, `lapb_check_iframes_acked()`, and `lapb_check_need_response()`. It uses `write_queue`, `ack_queue`, `vs`, `vr`, `va`, `window`, `mode`, and condition flags such as `LAPB_PEER_RX_BUSY_CONDITION` and `LAPB_ACK_PENDING_CONDITION`.

## Control flow
`lapb_kick()` computes the sequence modulus, current send start, and transmit-window end. If the peer is not busy and outbound data is queued, it copies each skb, sends the copy as an I frame, advances `vs`, and moves the original skb to the acknowledgment queue until the window fills. Transmission starts T1 if needed and clears pending acknowledgment state. `lapb_transmit_buffer()` prepends the correct LAPB address byte according to DCE/MLP mode and command/response direction, then delegates the skb to the registered data transmit callback. Establishment sends SABM or SABME, starts T1, and stops T2.

## Dependencies
The file depends on LAPB constants and control block definitions from `<net/lapb.h>`, skb queue/copy helpers, callback dispatch through `lapb_data_transmit()`, control-frame construction in `lapb_subr.c`, and timer helpers from `lapb_timer.c`.

## Integration points
`lapb_iface.c` queues user data then calls `lapb_kick()`. `lapb_in.c` calls response and acknowledgment helpers after receiving frames. `lapb_timer.c` requeues and retransmits frames by calling `lapb_kick()` after T1 expiry.

## Risks
`lapb_kick()` transmits skb copies while keeping originals in `ack_queue`; allocation failure must requeue the original without losing ordering. Address-byte selection depends on mode and DCE role and must match decode logic. Window arithmetic wraps at standard or extended modulus, so off-by-one errors can stall or overrun the peer's receive window.

## Test/build signals
Tests should cover standard and extended sequence modes, DCE/DTE and MLP address selection, full and partial transmit windows, peer busy suppression, skb copy failure behavior, T1 start on first outstanding frame, and ACK processing through `lapb_check_iframes_acked()`.
