# Research: sources/linux/drivers/nfc/st-nci/ndlc.c

## Purpose

This file implements the ST low-level NDLC transport state machine between physical I2C/SPI links and the NCI core. It adds/removes NDLC packet control bytes, queues outbound and inbound frames, handles ACK/NACK/WAIT supervisor frames, manages retransmission, and detects link hard faults.

## Important APIs/Data Structures

- `struct llt_ndlc` holds PHY ops, NCI device, queues, timers, power state, hard-fault status, and state-machine work.
- `ndlc_open`, `ndlc_close`, `ndlc_send`, `ndlc_recv`, `ndlc_probe`, and `ndlc_remove` are exported to transports and the shared core.
- Three skb queues separate receive, send, and ACK-pending frames.
- T1 and T2 timers implement supervisor ACK and chip-availability timeouts.

## Control Flow

Open calls PHY enable and marks the link powered. Send prepends a data-frame PCB, queues the skb, and schedules state-machine work. The worker drains the send queue through the PHY, moves sent skbs to `ack_pending_q`, and starts T1/T2 timers. Receive queues inbound skbs and schedules the worker. The receive side strips the PCB: ACK frees one pending skb and stops timers, NACK requeues pending frames with retransmit bits set, WAIT extends T1, and data frames are passed to `nci_recv_frame`. If T1 expires, pending data is requeued; if T2 expires, the link closes and records `-EREMOTEIO`. Close sends a proprietary mode-off command, clears powered state, and disables the PHY.

## Dependencies

The file depends on sk_buff queues, timers, workqueues, jiffies, NCI core frame delivery, NCI proprietary command support, and PHY callbacks supplied by I2C/SPI transports.

## Integration Points

I2C/SPI transports call `ndlc_probe` and feed received frames to `ndlc_recv`. The shared ST-NCI core calls `ndlc_open`, `ndlc_close`, and `ndlc_send` through NCI callbacks. `ndlc_probe` immediately calls `st_nci_probe` to register the upper NCI device.

## Risks

Retransmission correctness depends on preserving skb ownership while skbs move between send and ACK-pending queues. T1/T2 timer races with workqueue processing can close the link or retransmit frames unexpectedly if timer state is mishandled. `ndlc_remove` purges receive and send queues but not explicitly `ack_pending_q`, so pending ownership must be quiesced by timer/work cancellation and core shutdown.

## Test/Build Signals

Build signals include exported NDLC symbols resolving in transports and the ST-NCI core. Runtime signals include ACK-driven queue draining, NACK retransmission, WAIT timer extension, data delivery to `nci_recv_frame`, and hard-fault behavior on T2 expiry or null receive.
