# Research: sources/linux/drivers/mailbox/omap-mailbox.c

## Purpose
`omap-mailbox.c` implements OMAP and TI K3 mailbox IP support. It exposes DT-described child mailboxes that combine TX/RX FIFO IDs, interrupt users, and IRQ resources into Linux mailbox channels.

## Important APIs/data structures
`struct omap_mbox_device` holds parent state, MMIO base, runtime PM data, interrupt context, user/fifo counts, and match data. `struct omap_mbox` stores each logical child channel, including name, IRQ, TX/RX FIFO descriptors, parent pointer, framework channel, interrupt type, and `send_no_irq` mode. `struct omap_mbox_fifo` stores register offsets and interrupt bits. Ops are `omap_mbox_chan_startup`, `omap_mbox_chan_send_data`, and `omap_mbox_chan_shutdown`.

## Control flow
Probe requires DT properties `ti,mbox-num-users` and `ti,mbox-num-fifos`, counts child nodes, maps MMIO, allocates channels, and parses each child `ti,mbox-tx` and `ti,mbox-rx` tuple into FIFO register offsets and IRQ bits. It registers a controller with `txdone_irq = true` because TX-ready interrupts drive framework completion. Startup runtime-resumes the device, requests a shared threaded IRQ, optionally switches a channel to ACK txdone for `ti,mbox-send-noirq`, and enables RX interrupts. Send writes a 32-bit value to the TX FIFO; if full, it enables TX interrupt and returns `-EBUSY`. RX interrupt drains all messages and passes them as pointer-cast integers. TX interrupt disables/acks TX and calls `mbox_chan_txdone()`.

## Dependencies
The driver depends on DT child-node configuration, MMIO accessors, IRQ handling, runtime PM, optional system sleep PM, and the mailbox framework.

## Integration points
`omap_mbox_of_xlate()` resolves a mailbox phandle by child node name. Compatible strings select interrupt register layout and exclusivity for OMAP2/3, OMAP4, AM654, and AM64.

## Risks
The message payload is only a 32-bit value cast through `void *`. Suspend on exclusive variants fails if any FIFO has unread messages. `send_no_irq` temporarily disables RX and manually reads/acks, so it must only be used with hardware/DT combinations that require that behavior.

## Test/build signals
Signals include parsing valid child mailbox nodes, revision log read under runtime PM, successful IRQ request per active channel, TX-ready completion, RX FIFO drain callbacks, and suspend/resume restoring IRQ enable registers.
