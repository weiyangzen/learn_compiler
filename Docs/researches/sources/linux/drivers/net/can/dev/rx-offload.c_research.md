# Research: sources/linux/drivers/net/can/dev/rx-offload.c

## Purpose
`rx-offload.c` provides generic CAN RX offload support for controllers that gather received frames in hardware mailboxes or FIFOs. It moves frame extraction out of hard IRQ context and delivers SKBs through NAPI while preserving timestamp order when requested.

## Important APIs/data structures
- Internal `struct can_rx_offload_cb` stores a 32-bit timestamp in `skb->cb`.
- Exports mailbox/FIFO collection helpers, queue helpers, echo-queue helpers, IRQ finish helpers, add/init functions, enable, and delete.
- Supports timestamp-sorted mailbox offload, FIFO offload, and manual queueing.
- Uses two SKB queues: an IRQ staging queue and a NAPI delivery queue.

## Control flow
Drivers collect pending mailbox/FIFO frames in IRQ context using offload helpers. Frames are read by a driver-provided `mailbox_read()` callback, timestamped, optionally sorted, and queued. `can_rx_offload_irq_finish()` splices the IRQ queue into the NAPI queue and schedules NAPI. The NAPI poll drains queued SKBs, updates stats for non-error frames, and calls `netif_receive_skb()`.

## Dependencies
- Depends on `linux/can/rx-offload.h`, SKB queues, NAPI, and CAN SKB helpers.
- Driver callbacks are responsible for actual hardware mailbox reads and overflow-buffer behavior.

## Integration points
- CAN controller drivers can use this file instead of custom RX NAPI queues.
- Echo SKB queue helpers integrate TX loopback completion into the same RX offload path.

## Risks
- Queue length limits drop frames once the software queue grows too large.
- Timestamp sorting uses 32-bit wraparound-aware subtraction; drivers must provide consistent timestamp units.
- `mailbox_read()` semantics are critical: it must free hardware mailboxes even on drop paths when requested.
- Manual mode forbids a mailbox callback, while FIFO/timestamp modes require one.

## Test/build signals
- Built with `CONFIG_CAN_RX_OFFLOAD`.
- Tests should cover timestamp ordering around wraparound, FIFO draining, queue overflow, NAPI completion/reschedule, threaded IRQ finish, and echo SKB queueing.
