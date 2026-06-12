# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-rx.c

## Purpose
`mcp251xfd-rx.c` handles receive FIFO interrupts for MCP251xFD. It determines how many hardware RX objects are pending, reads them from controller RAM, converts them into CAN or CAN-FD socket buffers, timestamps them, queues them through CAN RX offload, and advances hardware FIFO tails.

## Important APIs/data structures
The public API is `mcp251xfd_handle_rxif(struct mcp251xfd_priv *priv)`. Important helpers include `mcp251xfd_get_rx_len()`, `mcp251xfd_hw_rx_obj_to_skb()`, `mcp251xfd_handle_rxif_one()`, `mcp251xfd_rx_obj_read()`, and `mcp251xfd_handle_rxif_ring_uinc()`. The code operates on `struct mcp251xfd_rx_ring` and hardware RX object layouts from `mcp251xfd.h`.

## Control flow
The top-level handler iterates configured RX rings, skipping rings without pending RXIF unless coalescing requires ring 0. For each ring, it reads FIFO status, derives pending length from chip head and software tail, performs optional sanity checks against hardware tail, bulk-reads linear chunks, converts each object, and sends one SPI message containing the required number of UINC operations. If RX coalescing by time is enabled, it arms the RX IRQ hrtimer.

## Dependencies
Dependencies include regmap bulk reads via `priv->map_rx`, SPI sync transfer for UINC, CAN skb allocation, CAN RX offload, timecounter timestamp conversion, and register/bitfield helpers.

## Integration points
`mcp251xfd_irq()` calls this when RXIF is pending or RX-INT GPIO indicates receive data. The ring module prepares the UINC and IRQ reenable messages consumed here. Core error handling shares RX overflow state with this path through `priv->regs_status.rxif`.

## Risks
The file works around a controller erratum where FIFO head bits may be corrupted by rejecting RX objects whose converted timestamp is not newer than `last_valid`. Incorrect length or UINC accounting can drop frames, reread stale objects, or desynchronize software and hardware tails.

## Test/build signals
Runtime signals include successful RX traffic in CAN and CAN-FD modes, hardware timestamps on received skbs, no RX tail inconsistency warnings with sanity enabled, no unexpected `rx_fifo_errors`, and correct behavior when RX interrupt coalescing is enabled.
