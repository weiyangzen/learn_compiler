# Research: sources/linux/drivers/net/can/spi/mcp251xfd/mcp251xfd-tef.c

## Purpose
`mcp251xfd-tef.c` handles Transmit Event FIFO interrupts. It reads completed TX event objects, validates their sequence numbers, timestamps echo skbs, completes netdev queue accounting, advances hardware TEF tails, wakes the TX queue, and cooperates with ECC recovery state.

## Important APIs/data structures
The public API is `mcp251xfd_handle_tefif(struct mcp251xfd_priv *priv)`. Key helpers are `mcp251xfd_get_tef_len()`, `mcp251xfd_tef_obj_read()`, `mcp251xfd_handle_tefif_one()`, `mcp251xfd_check_tef_tail()`, and `mcp251xfd_ecc_tefif_successful()`. It uses `struct mcp251xfd_hw_tef_obj`, `mcp251xfd_tef_ring`, and `mcp251xfd_tx_ring`.

## Control flow
The handler reads TX FIFO status to determine how many TEF objects are pending, including special handling for apparently empty or less-than-half-full states when software has no TX buffers free. It bulk-reads one or two linear TEF chunks, processes each object in order, stops at old/stale sequence numbers, sends a SPI message of UINC operations for handled entries, advances TX ring tail, completes queue byte accounting, validates TEF tail when sanity checks are enabled, clears ECC tracking, wakes the netdev TX queue if space exists, and optionally arms the TX IRQ coalescing timer.

## Dependencies
It depends on regmap RAM reads, SPI sync transfers, CAN RX offload echo timestamp APIs, netdev queue accounting, timecounter timestamp conversion, and register bitfield helpers.

## Integration points
`mcp251xfd_irq()` dispatches TEFIF here. `mcp251xfd-tx.c` creates echo skbs and sequence numbers consumed here. `mcp251xfd-ring.c` prepares TEF UINC and IRQ coalescing messages.

## Risks
The sequence check mitigates a hardware FIFO index erratum; mishandling it can complete stale TX events or leak echo skbs. Queue wake barriers and tail accounting are concurrency-sensitive with `ndo_start_xmit`.

## Test/build signals
Functional signals include completed TX packets/bytes, timestamped echo skbs, queue wakeup after FIFO pressure, no TEF tail inconsistency warnings with sanity enabled, and stable TX under coalescing and CAN-FD loads.
