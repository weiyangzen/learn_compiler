# Research: sources/linux/net/x25/x25_in.c

## Purpose

`x25_in.c` implements the X.25 packet-layer receive state machines for call establishment, connected data transfer, reset, clear, and delayed call acceptance.

## Important APIs/Data Structures

- `x25_process_rx_frame()` decodes a packet and dispatches by `x25->state`.
- `x25_backlog_rcv()` processes sk_buffs queued while the socket was owned by user context.
- State handlers cover `X25_STATE_1` through `X25_STATE_5`.
- `x25_queue_rx_frame()` handles M-bit fragmentation and delivery to the socket receive queue.

## Control Flow

Incoming frames are decoded by `x25_decode()`. State 1 accepts `CALL_ACCEPTED`, parses addresses/facilities/call-user-data, and transitions to established, or handles clear/collision. State 2 waits for clear confirmation. State 3 handles reset, clear, RR/RNR acknowledgements, data sequencing, receive-window acknowledgements, and interrupt frames. State 4 waits for reset confirmation and requeues unacknowledged frames. State 5 waits for user-approved call acceptance while still handling clear requests. After each frame, `x25_kick()` tries to advance transmission.

## Dependencies

The file depends on socket locking/backlog rules, `x25_decode()`, `x25_write_internal()`, output queue helpers, timer helpers, facilities parsing, disconnect handling, and receive-buffer accounting.

## Integration Points

`x25_dev.c` calls `x25_process_rx_frame()` for frames matching an existing socket. `af_x25.c` installs `x25_backlog_rcv()` as `sk_backlog_rcv`. `x25_out.c` and `x25_subr.c` provide the send-window and acknowledgement helpers used by the receive state machine.

## Risks

Sequence-number validation failures trigger resets and queue purges, so off-by-one errors can drop virtual circuits. Fragment reassembly must avoid `USHRT_MAX` overflow. Malformed short control frames cause clear requests. Receive-buffer pressure sets own-RX-busy state and affects acknowledgement behavior.

## Test/Build Signals

Tests should exercise call accepted, clear request/confirmation, reset request/confirmation, RR/RNR acknowledgement progression, invalid `N(R)` resets, M-bit reassembly, interrupt data, backlog processing, and socket wakeups on establishment/data arrival.
