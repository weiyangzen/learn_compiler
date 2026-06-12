# Research: sources/linux/drivers/dma/sh/usb-dmac.c

## Purpose
This file implements the Renesas USB DMAC driver as a DMAengine slave-only provider. It uses `virt-dma` for queued transactions, prepares simple SG-based per-transfer state, drives one SG segment at a time through channel registers, and reports residue for USB FIFO style transfers.

## Important APIs/Data Structures
- `struct usb_dmac` holds the controller-wide `dma_device`, MMIO base, and channel array.
- `struct usb_dmac_chan` embeds `virt_dma_chan` and tracks MMIO base, IRQ, the currently running descriptor, and two private descriptor reuse lists: `desc_got` and `desc_freed`.
- `struct usb_dmac_desc` extends `virt_dma_desc` with direction, SG array sizing, current SG index, completion residue, done cookie, and an inline flexible array of `struct usb_dmac_sg`.
- DMAengine callbacks are `usb_dmac_alloc_chan_resources`, `usb_dmac_free_chan_resources`, `usb_dmac_prep_slave_sg`, `usb_dmac_chan_terminate_all`, `usb_dmac_tx_status`, and `usb_dmac_issue_pending`.
- OF allocation uses `usb_dmac_of_xlate()` and `usb_dmac_chan_filter()` with a single fixed channel/FIFO argument.

## Control Flow
- Probe parses `dma-channels`, allocates the channel array, maps MMIO, enables runtime PM, resets/enables the controller with `usb_dmac_init()`, probes channels and IRQs, registers the OF DMA provider, configures the DMAengine device, registers it, and drops the runtime PM reference.
- Per-channel probe resolves an IRQ by `ch%u` name, requests a shared IRQ, initializes `virt-dma`, and initializes the private descriptor reuse lists.
- Channel resource allocation preallocates a pool of flexible software descriptors and takes a runtime PM reference; free tears the channel down by halting hardware, freeing descriptors, releasing `virt-dma` resources, and dropping runtime PM.
- `usb_dmac_prep_slave_sg()` copies the caller’s SG list into a reusable `usb_dmac_desc` and returns a `virt-dma` prepared descriptor.
- `usb_dmac_issue_pending()` uses `vchan_issue_pending()` and, if the channel is idle, `usb_dmac_chan_start_desc()` removes the next issued virtual descriptor from the `virt-dma` list, installs it as `chan->desc`, resets `sg_index`, and starts the first SG element with `usb_dmac_chan_start_sg()`.
- The IRQ handler checks TE/SP/NULL bits in `USB_DMACHCR`, clears the relevant status bits, and on transfer-end calls `usb_dmac_isr_transfer_end()`. That function either advances to the next SG entry or records final residue, stores the done cookie, completes the virtual descriptor, and starts the next queued request.
- Residue reporting distinguishes completed cookies stored on the `desc_freed` list from in-flight descriptors and computes the current SG residue using the live SAR/DAR register offset rather than TCR.
- Runtime suspend halts each initialized channel; runtime resume reinitializes the global DMAC state.

## Dependencies
- DMAengine core plus `../dmaengine.h` and `../virt-dma.h`.
- OF DMA provider support and runtime PM.
- Standard IRQ, list, slab, scatterlist, and spinlock facilities.
- DMA mapping is minimal here because SG addresses are already DMA addresses from callers.

## Integration Points
- Intended for fixed USB controller FIFOs; DT clients request a specific channel number and the filter rejects mismatches.
- Exposes only `DMA_SLAVE` capability with 32-byte transfer width/alignment assumptions and burst-granularity residue.
- Relies on the `virt-dma` framework for issued descriptor ordering and async completion mechanics.

## Risks
- `usb_dmac_soft_reset()` iterates over channel count but checks `usb_dmac_chan_is_busy(uchan)` each time instead of `channels[i]`, so the “all channels idle” guard is weaker than it appears.
- Residue handling for completed transfers depends on descriptors lingering on the `desc_freed` list with remembered `done_cookie` / `residue`, so aggressive descriptor reuse patterns need that bookkeeping to stay correct.
- The driver hardcodes a 32-byte transfer granularity and channel programming model, which is appropriate for this hardware but restrictive for clients.
- There is no separate threaded IRQ; callbacks and SG advancement happen directly under the channel spinlock in hard IRQ context.

## Test/Build Signals
- Built as `module_platform_driver(usb_dmac_driver)`.
- OF match table advertises `"renesas,usb-dmac"`.
- Probe validates `dma-channels`, MMIO mapping, runtime PM bring-up, controller reset, named IRQ lookup, OF DMA registration, and DMAengine registration.
- Runtime diagnostics include warnings for bad SG length, reset/init failure, and IRQ request failures, plus residue/completion debug traces through the DMAengine and `virt-dma` paths.
