# Research: sources/linux/drivers/mailbox/hi6220-mailbox.c

## Purpose
This driver implements the HiSilicon Hi6220 mailbox controller. It supports 32 channels with eight-word messages and can use either IRQ-based TX acknowledgements or polling, depending on a device tree property.

## Important APIs/Data Structures
- `struct hi6220_mbox` owns MMIO regions, IRQ, channel array, IRQ-to-channel map, mailbox controller, and flexible per-channel metadata.
- `struct hi6220_mbox_chan` stores direction, destination IRQ, acknowledgement IRQ, slot, and parent pointer.
- `hi6220_mbox_ops` implements send, startup, shutdown, and polling last-tx-done.
- `hi6220_mbox_xlate()` consumes channel index, destination IRQ, and ack IRQ mailbox cells.

## Control Flow
Probe allocates state for 32 channels, maps IPC and mailbox buffer resources, requests the shared IRQ, initializes controller fields, clears and unmasks interrupt vectors, chooses TX completion mode from `hi6220,mbox-tx-noirq`, and registers the controller through a core initcall platform driver. OF translation validates channel and IRQ indices, records destination/ack bits, and maps the ack IRQ to the channel. Startup enables the channel's ack interrupt. Send marks the channel as TX, sets mailbox state and ACK mode, writes eight words, and triggers the remote interrupt. The IRQ handler reads pending ack status bits; for TX channels it calls `mbox_chan_txdone()`, and for RX-style channels it reads eight words and delivers data, then clears the IRQ and marks the slot idle. Shutdown disables the ack interrupt and removes the IRQ map entry.

## Dependencies
The driver depends on two MMIO resources, one interrupt, OF compatible `hisilicon,hi6220-mbox`, optional property `hi6220,mbox-tx-noirq`, mailbox controller APIs, kfifo headers, and early platform registration.

## Integration Points
Device tree clients provide the logical channel and hardware IRQ bit mapping. The mailbox controller either advertises `txdone_irq` or `txdone_poll`. RX delivery uses the same ack interrupt path when a channel's direction is not TX.

## Risks
The IRQ map only rejects an ack IRQ already mapped to the same channel, not all non-NULL users, so conflicting mappings should be reviewed. `hi6220_mbox_last_tx_done()` contains `BUG_ON(mbox->tx_irq_mode)`, so it must never be called in IRQ-completion mode. Payload size is fixed at eight words.

## Test/Build Signals
Build should validate flexible array allocation with `struct_size()` and core initcall registration. Runtime tests should cover both TX IRQ and polling modes, invalid mailbox cells, ack IRQ mapping conflicts, TX completion IRQs, RX data delivery, and shutdown interrupt masking.
