# Research: sources/linux/net/lapb/lapb_subr.c

## Purpose
This file contains shared LAPB protocol utilities for queue cleanup, acknowledgment queue maintenance, N(R) validation, frame decoding, supervisory/unnumbered control-frame creation, and FRMR generation.

## Important APIs/data structures
Important functions are `lapb_clear_queues()`, `lapb_frames_acked()`, `lapb_requeue_frames()`, `lapb_validate_nr()`, `lapb_decode()`, `lapb_send_control()`, and `lapb_transmit_frmr()`. `struct lapb_frame` captures decoded type, command/response direction, poll/final bit, N(S), N(R), and raw control bytes. The control block queues, sequence variables, mode flags, and FRMR fields drive most routines.

## Control flow
Acknowledgment handling removes skbs from `ack_queue` until `va` reaches the received N(R). Requeueing moves unacknowledged frames back to `write_queue` preserving order for retransmission. `lapb_decode()` validates enough data is present, decodes the address byte into command/response according to DCE/MLP mode, then parses standard or extended I/S/U control formats and pulls consumed bytes from the skb. `lapb_send_control()` allocates a small skb, writes the requested control frame with correct poll/final and receive sequence bits, then sends it through `lapb_transmit_buffer()`. `lapb_transmit_frmr()` builds standard or extended FRMR information from stored rejection context.

## Dependencies
The file depends on skb pull/allocation helpers, LAPB constants from `<net/lapb.h>`, output transmission from `lapb_out.c`, and state-machine callers in `lapb_in.c` and `lapb_timer.c`.

## Integration points
All LAPB state-machine files use these routines: input decoding gates receive handling, timer expiry uses requeueing and FRMR retransmission, and output/control logic uses shared transmit helpers.

## Risks
Decode mutates skb data by pulling header bytes, so callers must not expect the original LAPB header after successful decode. Extended-mode parsing sometimes needs two control bytes; insufficient pull checks would lead to out-of-bounds access. FRMR content must reflect the offending frame accurately or peers may reset incorrectly. Queue reordering bugs can break retransmission semantics.

## Test/build signals
Tests should include standard and extended I/S/U decode, invalid short skbs, DCE/DTE and MLP address command/response decoding, queue acknowledgment wraparound, retransmission requeue ordering, RR/RNR/REJ/UA/DM/DISC/SABM(E) construction, and FRMR payload layout.
