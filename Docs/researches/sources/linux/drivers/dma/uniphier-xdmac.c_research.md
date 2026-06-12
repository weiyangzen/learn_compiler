# Research: sources/linux/drivers/dma/uniphier-xdmac.c

## Purpose
This file implements the UniPhier external DMA controller, supporting both `DMA_MEMCPY` and slave SG transfers on top of `virt-dma`. It models transfers as arrays of per-node register programming tuples, advances node-by-node in the IRQ path, and exposes channels through a device-tree translator that also passes a request-factor parameter.

## Important APIs/data structures
- `struct uniphier_xdmac_desc_node`: one hardware transfer step with source, destination, burst size, and burst count.
- `struct uniphier_xdmac_desc`: virtual descriptor containing an array of nodes, current node index, and transfer direction.
- `struct uniphier_xdmac_chan`: virtual channel wrapper holding the live descriptor `xd`, saved `dma_slave_config`, channel ID, and DT-provided `req_factor`.
- Key helpers:
  - `uniphier_xdmac_chan_start()` writes the current node into channel registers and asserts the transfer request bit.
  - `uniphier_xdmac_chan_stop()` disables interrupts, stops the channel, and polls until hardware is idle.
  - `uniphier_xdmac_start()` dequeues the next virtual descriptor.
- DMAengine hooks include memcpy/slave prep, `device_config`, terminate, synchronize, and issue-pending operations.

## Control flow
Probe reads `dma-channels` from DT, maps the register block, initializes `dma_device` capability bits and per-channel `virt-dma` state, installs one shared IRQ for all channels, registers the DMAengine device, and publishes an OF DMA controller. For memcpy, `uniphier_xdmac_prep_dma_memcpy()` splits a transfer into nodes bounded by `XDMAC_MAX_WORD_SIZE * XDMAC_MAX_WORDS`. For slave transfers, `uniphier_xdmac_prep_slave_sg()` derives bus width and burst limits from `dma_slave_config`, validates alignment and transfer-size limits, and builds one node per SG entry. `uniphier_xdmac_issue_pending()` starts queued work when idle. On interrupt, the shared ISR walks all channels and `uniphier_xdmac_chan_irq()` checks completion/error bits, stops the channel on error, advances to the next node on normal completion, completes the descriptor when all nodes are consumed, and starts the next queued descriptor if available.

## Dependencies
- `virt-dma`, DMAengine core, OF DMA infrastructure, MMIO, and atomic polling helpers.
- The controller relies on `dma_slave_config` for source/destination addresses, bus widths, and maxburst settings.

## Integration points
- Exposes both `DMA_MEMCPY` and `DMA_SLAVE`.
- OF translation uses `of_dma_uniphier_xlate()`, where DT args provide both channel ID and request factor; users must match that two-cell contract.
- Uses `virt-dma` for queue management and callback delivery.

## Risks
- Slave SG transfers reject any segment whose length is not an integer multiple of `maxburst * buswidth`; the file explicitly notes arbitrary-size residual handling is unsupported.
- `device_tx_status` is set to plain `dma_cookie_status`, so no hardware-specific residue is reported despite the hardware advancing node-by-node.
- The shared IRQ handler scans all channels every interrupt, which is simple but potentially wasteful on systems with many channels.
- Removal has the same termination-failure caveat as the UniPhier MIO driver: a failed synchronous terminate can leave leaks or use-after-free risk.

## Test/build signals
- Build signal: platform driver with OF match `"socionext,uniphier-xdmac"`.
- Runtime signal: probe validates DT channel count and IRQ wiring; slave prep emits direct errors for overlarge bursts, unaligned segment sizes, and transfer-size overflow.
- Functional signal: successful operation should show node-by-node progression, with `cur_node` incrementing until a `vchan_cookie_complete()` ends the descriptor.
