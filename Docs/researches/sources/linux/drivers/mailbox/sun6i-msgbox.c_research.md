# Research: sources/linux/drivers/mailbox/sun6i-msgbox.c

## Purpose
`sun6i-msgbox.c` implements the Allwinner sun6i/sun8i/sun9i/sun50i message box controller. It exposes eight hardware channels whose directions are configured by firmware and supports RX interrupts plus polled TX completion.

## Important APIs/data structures
`struct sun6i_msgbox` contains the mailbox controller, clock, spinlock, and MMIO registers. Helpers derive the channel number from pointer arithmetic and convert a channel to the private controller. Ops are `sun6i_msgbox_send_data`, `sun6i_msgbox_startup`, `sun6i_msgbox_shutdown`, `sun6i_msgbox_last_tx_done`, and `sun6i_msgbox_peek_data`.

## Control flow
Probe allocates state and eight channels, enables the clock, deasserts reset without later reasserting it, maps MMIO, disables local IRQs, requests the IRQ, initializes controller fields with poll period 5 ms, and registers the controller. Startup checks whether the channel is RX-directed, flushes any existing receive FIFO, clears pending RX IRQ, and enables RX IRQ under a spinlock. TX checks that the channel is configured for TX and writes the `u32` message to the data register. The IRQ handler intersects local IRQ enable and status, loops over RX channels, repeatedly peeks and reads messages, calls `mbox_chan_received_data()` for each, and clears the IRQ after FIFO empty. Shutdown disables RX IRQ and flushes until the status bit clears. TX completion polls the remote IRQ status and treats the message as complete once the remote RX IRQ is cleared.

## Dependencies
The driver depends on OF platform probing, clock/reset controls, MMIO access, IRQ parsing, spinlocks, and the mailbox controller framework.

## Integration points
It matches `allwinner,sun6i-a31-msgbox` and uses default index-based mailbox channels. It shares hardware with platform firmware and trusts firmware for channel direction setup.

## Risks
Using a channel in the wrong direction can put hardware in a bad state; the driver warns and drops TX. RX callbacks receive pointers to stack-local `u32` values. The reset line is deliberately not asserted on failure/removal because firmware may share the block.

## Test/build signals
Signals include clock enable and reset deassertion, IRQ registration, startup enabling only RX-directed channels, FIFO drain behavior, warning-free TX on TX-directed channels, polled TX completion based on remote IRQ clearing, and clean unregister/clock disable on remove.
