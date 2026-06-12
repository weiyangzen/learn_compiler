# Research: sources/linux/drivers/mailbox/sprd-mailbox.c

## Purpose
`sprd-mailbox.c` implements Spreadtrum/Unisoc mailbox controllers. It uses an inbox FIFO for outgoing messages, one or more outbox FIFOs for incoming messages, and supports R1 and R2 hardware variants.

## Important APIs/data structures
`struct sprd_mbox_priv` contains the mailbox controller, device, inbox/outbox/supplementary MMIO bases, outbox FIFO depth, variant info, startup lock/refcount, and up to sixteen channels. `struct sprd_mbox_info` records hardware version and optional supplementary outbox ID. Ops are `sprd_mbox_send_data`, `sprd_mbox_flush`, `sprd_mbox_startup`, and `sprd_mbox_shutdown`.

## Control flow
Probe loads match data, maps inbox and outbox resources, enables the `enable` clock, requests named inbox/outbox IRQs and optional supplementary outbox IRQ, computes FIFO depth, sets channel count based on hardware version, assigns channel IDs as private data, and registers a txdone-IRQ controller. Startup is refcounted: the first active channel resets outbox FIFO mode and unmasks inbox-delivery and outbox-not-empty interrupts. Sending writes two `u32` message words, writes the target channel ID, and triggers the inbox. Inbox IRQ checks delivery bits, clears delivery/overflow state, and calls `mbox_chan_txdone()` for channels whose busy bit cleared. Outbox IRQ computes FIFO length from read/write pointers, drains messages, dispatches to `mbox_chan_received_data()` by message ID, triggers pointer update, and clears IRQ status.

## Dependencies
The driver depends on OF match data, named IRQs, clocks, MMIO FIFO semantics, jiffies/udelay for flush, mutex locking, and the mailbox framework.

## Integration points
Compatible strings select `sprd,sc9860-mailbox`, `sprd,sc9863a-mailbox`, or `sprd,ums9230-mailbox`. Clients use default index-based channels with fixed 8-byte messages.

## Risks
RX callback passes a pointer to a stack-local two-word array. Outbox message IDs are used directly as channel indices and must be valid hardware values. Refcounted interrupt masking assumes balanced startup/shutdown across framework clients. R1/R2 status bit interpretation diverges and must remain matched to variant data.

## Test/build signals
Signals include named IRQ acquisition, optional supplementary outbox handling, correct channel count for R1/R2, TX done on inbox delivery clear, outbox FIFO drain callbacks, flush timeout behavior, and interrupt mask changes only on first startup/final shutdown.
