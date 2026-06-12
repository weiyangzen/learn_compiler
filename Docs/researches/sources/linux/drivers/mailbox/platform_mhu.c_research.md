# Research: sources/linux/drivers/mailbox/platform_mhu.c

## Purpose
`platform_mhu.c` implements a simple platform MHU mailbox driver for Amlogic Meson GXBB-style hardware. It exposes three channels corresponding to secure, low-priority, and high-priority MHU windows.

## Important APIs/data structures
`struct platform_mhu` contains the MMIO base, three `platform_mhu_link` entries, three framework channels, and mailbox controller. Each link stores an IRQ and TX/RX register pointers. Ops are `platform_mhu_send_data`, `platform_mhu_startup`, `platform_mhu_shutdown`, and `platform_mhu_last_tx_done`.

## Control flow
Probe maps the single MMIO resource, derives the three RX register windows and corresponding TX register offsets, gets one IRQ per channel, sets each channel's private link, and registers a polled-txdone controller with a 1 ms period. Startup clears any pending TX status and requests the channel IRQ. TX writes the supplied `u32` to the TX interrupt set register. RX interrupt reads status, returns `IRQ_NONE` if zero, passes the status value to the mailbox client, and clears the status bits. Shutdown frees the IRQ. TX completion polls until the TX status register is zero.

## Dependencies
The driver depends on platform/OF probing, MMIO register layout, per-channel IRQs, and mailbox controller APIs.

## Integration points
It matches `amlogic,meson-gxbb-mhu` and uses the default index-based mailbox channel translation. Clients exchange 32-bit interrupt/status values.

## Risks
The RX callback receives a pointer to a stack-local `u32`; clients must copy it synchronously. Startup requests IRQs manually, so channel lifecycle must pair with shutdown. No clock/reset handling appears in this file.

## Test/build signals
Signals include three IRQ resources, successful controller registration, RX status callbacks, status clearing, and polled TX completion after the remote side clears the interrupt.
