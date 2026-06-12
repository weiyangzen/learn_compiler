# Research: sources/linux/drivers/mailbox/rockchip-mailbox.c

## Purpose
`rockchip-mailbox.c` implements the Rockchip RK3368 mailbox for CPU-to-MCU communication. It exposes four channels with A2B command/data registers and B2A interrupt-driven replies.

## Important APIs/data structures
`struct rockchip_mbox` embeds the controller, peripheral clock, MMIO base, computed buffer size, and flexible array of `rockchip_mbox_chan`. Each channel stores index, IRQ, current message pointer, and parent pointer. `struct rockchip_mbox_msg` contains a command and requested RX size. Ops are `rockchip_mbox_send_data`, `rockchip_mbox_startup`, and `rockchip_mbox_shutdown`.

## Control flow
Probe obtains variant channel count, allocates controller and channels, maps MMIO while keeping resource size for buffer calculation, enables `pclk_mailbox`, requests one threaded IRQ per channel, initializes channel metadata, and registers the controller with `txdone_irq = true`. Startup enables all B2A interrupts. Sending validates the message and RX size, stores the message pointer in channel state, writes command and RX size to A2B registers. The hard IRQ checks B2A status for the matching channel and clears the status bit, then wakes the thread. The threaded handler retrieves the stored message pointer, calls `mbox_chan_received_data()` with it, clears the stored pointer, and logs the command.

## Dependencies
The driver depends on Rockchip DT match data, platform MMIO resources, clocks, threaded IRQs, and mailbox controller APIs.

## Integration points
It matches `rockchip,rk3368-mailbox` and exposes default index-based mailbox channels. Clients pass `struct rockchip_mbox_msg` and use the callback as the reply signal.

## Risks
Several paths use `mb->chans` without indexing from `chan`, so channel-specific behavior relies on the first channel pointer pattern and should be reviewed carefully. The stored message pointer must remain valid until the B2A IRQ thread runs. The clock is enabled at probe and not disabled in this file.

## Test/build signals
Signals include clock enable, four IRQ requests, valid buffer-size rejection for too-large RX sizes, B2A IRQ wake/thread delivery, stored message pointer clearing, and mailbox registration for RK3368.
