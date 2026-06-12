# Research: sources/linux/drivers/dma/sh/rcar-dmac.c

## Purpose
This file implements the Renesas R-Car Gen2/Gen3/Gen4 DMA engine driver. It exposes DMAengine `DMA_MEMCPY`, `DMA_SLAVE`, and cyclic slave transfers, manages per-channel software descriptors and optional hardware descriptor chains, handles DT-based channel allocation, and coordinates runtime PM, IRQ completion, and shutdown/reset behavior.

## Important APIs/Data Structures
- `struct rcar_dmac` owns the controller-wide `dma_device`, MMIO bases, channel array, channel mask, and a bitmap of in-use DT module IDs.
- `struct rcar_dmac_chan` owns one DMA channel, including source/destination slave configuration, mapped slave address state, IRQ number, spinlock, and descriptor lists: `free`, `pending`, `active`, `done`, `wait`, plus free transfer chunks and allocation pages.
- `struct rcar_dmac_desc` is the software transaction object. It carries `dma_async_tx_descriptor`, transfer direction, computed CHCR configuration, chunk list, running chunk pointer, byte size, cyclic flag, and optional coherent hardware descriptor memory.
- `struct rcar_dmac_xfer_chunk` models one hardware transfer segment with source, destination, and size.
- DMAengine entry points are wired in probe: `rcar_dmac_alloc_chan_resources`, `rcar_dmac_free_chan_resources`, `rcar_dmac_prep_dma_memcpy`, `rcar_dmac_prep_slave_sg`, `rcar_dmac_prep_dma_cyclic`, `rcar_dmac_device_config`, `rcar_dmac_chan_pause`, `rcar_dmac_chan_terminate_all`, `rcar_dmac_tx_status`, `rcar_dmac_issue_pending`, and `rcar_dmac_device_synchronize`.
- OF integration uses `rcar_dmac_of_xlate()` plus `rcar_dmac_chan_filter()` to allocate slave channels keyed by a DT MID/RID argument and to reserve `dmac->modules` bits.

## Control Flow
- Probe reads SoC match data, parses `dma-channels` and `dma-channel-mask`, sets a 40-bit DMA mask, optionally drops channel 0 when the device is IOMMU-mapped, maps MMIO resources, initializes runtime PM, resets the controller via `rcar_dmac_init()`, sets DMAengine capabilities/callbacks, probes per-channel IRQs, registers as an OF DMA controller, then registers the DMAengine device.
- Descriptor preparation goes through `rcar_dmac_chan_prep_sg()`. It allocates one `rcar_dmac_desc`, splits SG elements into `rcar_dmac_xfer_chunk` objects respecting TCR limits and 4 GiB boundary constraints, computes CHCR bits in `rcar_dmac_chan_configure_desc()`, and optionally builds coherent hardware descriptors when multiple chunks fit one 4 GiB region.
- `rcar_dmac_tx_submit()` assigns a cookie and queues the descriptor on `pending`; `rcar_dmac_issue_pending()` splices `pending` into `active` and starts the first descriptor if the channel is idle.
- `rcar_dmac_chan_start_xfer()` programs either direct SAR/DAR/TCR registers or descriptor-mode registers (`DMADPBASE`, `DMACHCRB`, `DMADPCR`) and enables transfer/interrupt bits.
- IRQ top half `rcar_dmac_isr_channel()` clears TE/DSE/CAE conditions, handles channel address errors, advances chunks or completes descriptors via `rcar_dmac_isr_transfer_end()` / `rcar_dmac_isr_desc_stage_end()`, and may wake the threaded handler.
- IRQ thread `rcar_dmac_isr_channel_thread()` invokes cyclic callbacks per period, calls `dma_cookie_complete()` for done descriptors, invokes completion callbacks, moves descriptors to the `wait` list, and recycles acked descriptors.
- Teardown paths stop the channel, synchronize IRQs, clear DT MID/RID allocation, free coherent hardware descriptor buffers, free page-backed software descriptor/chunk pools, unmap slave resources, and drop runtime PM usage.

## Dependencies
- Linux DMAengine core and local helper header `../dmaengine.h`.
- DT/OF DMA provider plumbing via `of_dma_controller_register()`.
- Runtime PM (`pm_runtime_enable`, `pm_runtime_resume_and_get`, `pm_runtime_put`).
- DMA mapping APIs for slave resource mapping and coherent descriptor memory (`dma_map_resource`, `dma_alloc_coherent`).
- IRQ core through `devm_request_threaded_irq()` and `synchronize_irq()`.
- Standard kernel list, bitmap, spinlock, slab, and page allocation helpers.

## Integration Points
- DMA clients interact through standard DMAengine APIs; slave clients must first call `device_config` to populate source/destination addresses and widths.
- DT consumers request channels through the controller’s OF DMA provider with a single MID/RID argument; that value is stored in `rchan->mid_rid` and written to `RCAR_DMARS` before transfer start.
- The driver relies on SoC-specific match data (`struct rcar_dmac_of_data`) to decide whether channel registers are in a separate MMIO resource or offset from the controller base.
- Runtime PM resume calls `rcar_dmac_init()` to restore global controller state; shutdown stops all channels without full resource teardown.

## Risks
- `rcar_dmac_chan_terminate_all()` explicitly notes that a threaded IRQ may still be running after the channel is halted; cleanup correctness depends on later synchronization by callers that need stronger guarantees.
- Residue reporting is complex in descriptor mode and depends on stable reads of `DMACHCRB` and `DMATCRB`; the code warns if register values shift during sampling.
- Hardware descriptor mode is disabled when transfers cross 4 GiB boundaries or cannot allocate coherent memory, so behavior and performance differ depending on address layout.
- Channel allocation for DT slaves is built around a filter callback that the file itself calls out as architecturally awkward; correctness depends on the `modules` bitmap being released on channel free.
- An IOMMU-related hardware bug forces channel 0 masking on mapped devices, reducing usable capacity and making channel availability platform-dependent.

## Test/Build Signals
- Built as a platform driver via `module_platform_driver(rcar_dmac_driver)`.
- Match table advertises `"renesas,rcar-dmac"`, `"renesas,rcar-gen4-dmac"`, and the compatibility alias `"renesas,dmac-r8a779a0"`.
- Probe-time validation checks `dma-channels`, `dma-channel-mask`, DMA mask setup, resource mapping, runtime PM bring-up, reset, IRQ registration, OF controller registration, and DMAengine registration.
- The file contains multiple `WARN`, `WARN_ONCE`, and `dev_err` paths around residue continuity, missing descriptors, CHCR DE clearing, mapping failures, and address errors, which are the main runtime diagnostics available from this file.
