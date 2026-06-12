# Research: sources/linux/net/x25/x25_subr.c

## Purpose

`x25_subr.c` contains shared X.25 packet-layer helpers for queue cleanup, acknowledgement processing, retransmission requeueing, sequence validation, internal control-frame generation, frame decoding, disconnect handling, and receive-buffer busy recovery.

## Important APIs/Data Structures

- `x25_clear_queues()`, `x25_frames_acked()`, and `x25_requeue_frames()` manage socket sk_buff queues.
- `x25_validate_nr()` validates acknowledgement numbers against `va` and `vs`.
- `x25_write_internal()` builds control frames such as call request, call accepted, clear, reset, RR, RNR, and confirmations.
- `x25_decode()` parses received frame type and sequence bits.
- `x25_disconnect()` centralizes virtual-circuit teardown.
- `x25_check_rbuf()` clears own-RX-busy when receive memory drops.

## Control Flow

Acknowledged frames are removed from `ack_queue` while advancing `va`; reset requeueing moves unacknowledged frames back to `sk_write_queue`. Internal frame generation sizes an skb for the requested frame type, writes GFI/LCI according to standard or extended mode, serializes addresses/facilities/call-user-data when needed, and transmits through the link layer. Decode first recognizes fixed control opcodes, then parses RR/RNR/REJ and data frame sequence fields according to extended or standard mode. Disconnect purges queues, stops timers, sets close/error/shutdown state, wakes waiters, marks dead, and drops the neighbour reference.

## Dependencies

The file depends on X.25 constants, socket and sk_buff queues, facilities and address serialization helpers, timers, neighbour refcounts, link transmit, and TCP-style socket states.

## Integration Points

All major X.25 modules use this helper layer: `af_x25.c` for connect/release/send setup, `x25_in.c` for receive state transitions, `x25_out.c` for acknowledgement flow, and `x25_timer.c` for timeout actions.

## Risks

Control-frame construction must match negotiated standard versus extended sequence mode. Queue purges can drop user data during resets or disconnects. `x25_decode()` must reject short skbs before reading extended fields. Neighbour reference release occurs under `x25_list_lock`, making lock ordering important.

## Test/Build Signals

Tests should cover frame encoding/decoding for each control type, standard and extended sequence fields, acknowledgement queue advancement, reset requeue behavior, disconnect wakeups and errors, and receive-buffer busy clearing with RR emission.
