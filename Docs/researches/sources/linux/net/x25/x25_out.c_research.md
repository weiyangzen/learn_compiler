# Research: sources/linux/net/x25/x25_out.c

## Purpose

`x25_out.c` handles outbound data fragmentation, send-window scheduling, retransmission queueing, interrupt frame transmission, and enquiry responses for connected X.25 sockets.

## Important APIs/Data Structures

- `x25_output()` queues one or more data frames after packet-size fragmentation.
- `x25_kick()` sends queued frames while the peer window allows.
- `x25_enquiry_response()` sends RR or RNR based on receive-buffer busy state.
- The send path uses `sk_write_queue`, `x25->ack_queue`, `interrupt_out_queue`, and sequence variables `vs`, `va`, `vr`, `vl`.

## Control Flow

`x25_output()` compares payload length against negotiated packet size, preserves the existing header, and fragments large payloads while setting the M bit on all but the final fragment. `x25_kick()` first sends pending interrupt data if no interrupt is outstanding, then stops if peer RX is busy, computes the send-window end from `va` and `winsize_out`, clones write-queue skbs for transmission, stamps `N(S)` and `N(R)`, advances `vs`, and moves originals to the acknowledgement queue. Enquiry responses send RNR when local receive buffer is busy, otherwise RR.

## Dependencies

The file depends on sk_buff allocation/cloning, socket send-buffer ownership, neighbour extended/standard sequence mode, timers, `x25_transmit_link()`, and state/condition bits from `struct x25_sock`.

## Integration Points

`af_x25.c` calls `x25_output()` from `sendmsg()`. `x25_in.c` calls `x25_kick()` after receive processing. Timer and receive-buffer paths call `x25_enquiry_response()` to flush delayed acknowledgements.

## Risks

Fragment allocation failures can produce partial sends for nonblocking sockets. Cloned transmit frames depend on originals remaining in `ack_queue` until acknowledged. Window calculations differ between standard and extended modulus. Interrupts are serialized by `X25_INTERRUPT_FLAG`.

## Test/Build Signals

Tests should cover packet-size fragmentation and M-bit placement, standard versus extended sequence fields, send-window limiting, acknowledgement queue movement, peer RNR backpressure, interrupt send/confirmation, and T2 acknowledgement response behavior.
