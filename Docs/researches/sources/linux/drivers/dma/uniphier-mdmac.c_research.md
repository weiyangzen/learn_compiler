# Research: sources/linux/drivers/dma/uniphier-mdmac.c

## Purpose
This file implements the UniPhier MIO DMA controller as a slave-only DMAengine provider built on the `virt-dma` helper layer. It converts scatterlist segments into one-chunk-at-a-time hardware programming, advances through segments in the IRQ handler, and exports the controller through device tree channel translation by channel ID.

## Important APIs/data structures
- `struct uniphier_mdmac_desc`: virtual descriptor plus SG array, current segment index, and transfer direction.
- `struct uniphier_mdmac_chan`: `virt_dma_chan` wrapper holding the current live descriptor `md`, per-channel register base, and channel ID.
- `struct uniphier_mdmac_device`: aggregated `dma_device`, clock handle, MMIO base, and flexible array of channels.
- Key helpers:
  - `uniphier_mdmac_next_desc()` pops the next issued virtual descriptor.
  - `uniphier_mdmac_handle()` programs registers for the current SG element.
  - `uniphier_mdmac_abort()` sends the controller abort command and polls for acknowledgement.
- DMAengine hooks: `uniphier_mdmac_prep_slave_sg`, `uniphier_mdmac_issue_pending`, `uniphier_mdmac_tx_status`, `uniphier_mdmac_terminate_all`, `uniphier_mdmac_synchronize`, and `uniphier_mdmac_free_chan_resources`.

## Control flow
Probe counts IRQ lines to determine channel count, configures a 32-bit DMA mask, maps registers, enables the clock, initializes each channel with a shared IRQ handler, registers the DMAengine device, and exposes it through `of_dma_controller_register(..., of_dma_xlate_by_chan_id, ...)`. A client prepares a transfer through `uniphier_mdmac_prep_slave_sg()`, which allocates a `virt-dma` descriptor and stores the SG metadata. `uniphier_mdmac_issue_pending()` moves submitted descriptors to the issued list and starts execution if the channel is idle. Execution is serialized per SG entry: `uniphier_mdmac_handle()` writes mode/address/size registers, enables DONE interrupts, and triggers the channel start bit in the shared command register. The IRQ handler clears the interrupt, distinguishes abort completion from normal completion by testing `mc->md`, advances `sg_cur`, completes the descriptor via `vchan_cookie_complete()` when the SG list is exhausted, and either starts the next queued descriptor or programs the next SG element in the current descriptor.

## Dependencies
- `virt-dma` for queueing, cookie completion, descriptor freeing, and synchronization.
- Clock framework, OF DMA registration, DMA mapping policy, MMIO, IRQ, and polling helpers.
- DMAengine slave SG APIs and residue reporting.

## Integration points
- Registers a `dma_device` with `DMA_PRIVATE`, memory-to-device, and device-to-memory capabilities.
- OF clients obtain channels through `of_dma_xlate_by_chan_id`.
- `virt-dma` provides nearly all software queue semantics; this driver mainly supplies hardware start/abort and residue logic.

## Risks
- The driver programs either source or destination fixed address as zero, implying the actual device-side endpoint is not configured here; correct external hardware routing is assumed.
- Removal explicitly warns that failed `dmaengine_terminate_sync()` can lead to leaks or use-after-free if a live channel remains active.
- Residue is segment-granular and computed by reading the current size register plus queued SG lengths; unusual hardware behavior around aborts could skew it.

## Test/build signals
- Build signal: the file is a self-contained `module_platform_driver` with OF match table `"socionext,uniphier-mio-dmac"`.
- Runtime signal: probe will fail on DMA-mask, clock, or channel-IRQ setup issues; removal will emit `dev_alert()` if a channel cannot be terminated cleanly.
- Functional signal: a working channel should show sequential SG advancement, one interrupt per chunk, and correct DMAengine completion once `sg_cur` reaches `sg_len`.
