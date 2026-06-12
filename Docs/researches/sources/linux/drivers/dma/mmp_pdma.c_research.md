# Research: sources/linux/drivers/dma/mmp_pdma.c

## Purpose
This file implements the Marvell MMP PDMA controller, including a newer Spacemit K1-compatible 64-bit variant, as a dmaengine provider for memcpy, slave SG, and cyclic DMA. It multiplexes virtual channels onto hardware channels, builds linked descriptor chains in DMA pool memory, and computes residue by reading live hardware source/destination pointers.

## Important APIs/data structures
- `struct mmp_pdma_device`: top-level controller containing hardware channel count, MMIO base, dmaengine device, physical-channel array, selected ops table, and a lock protecting physical-channel allocation.
- `struct mmp_pdma_phy`: hardware channel state with index, base, and currently attached virtual channel.
- `struct mmp_pdma_chan`: virtual dmaengine channel with direction/config state, physical-channel assignment, descriptor lists, tasklet, DMA pool, and cyclic transfer bookkeeping.
- `struct mmp_pdma_desc_hw` and `struct mmp_pdma_desc_sw`: hardware descriptor format plus software list/async metadata.
- `struct mmp_pdma_ops`: abstraction layer for 32-bit vs 64-bit addressing, descriptor accessors, live register reads, run bits, and DMA mask width.
- Main dmaengine methods: resource alloc/free, prep memcpy, prep slave SG, prep cyclic, config, tx status, issue pending, terminate all.

## Control flow
- Probe maps MMIO, enables optional clock and reset, selects the ops table from DT match data, determines channel count from DT or platform data, decides whether IRQs are shared or per-channel, initializes each virtual channel plus optional per-channel IRQ, fills dmaengine capabilities/methods, sets the DMA mask from the ops width, registers the async device, and registers OF DMA translation.
- `lookup_phy()` allocates hardware channels lazily and by priority group when work needs to run.
- `mmp_pdma_alloc_chan_resources()` creates a DMA pool for software descriptors and resets channel state.
- Prep paths allocate one or more descriptors from the DMA pool:
  - `mmp_pdma_prep_memcpy()` splits large copies into linked descriptors capped by `PDMA_MAX_DESC_BYTES`.
  - `mmp_pdma_prep_slave_sg()` converts each SG segment into one or more linked descriptors configured from cached slave settings.
  - `mmp_pdma_prep_dma_cyclic()` builds a circular chain with `ENDIRQEN` on each period and points the final descriptor back to the first.
- `mmp_pdma_tx_submit()` assigns cookies to each child descriptor in the chain and moves the chain onto `chain_pending`.
- `mmp_pdma_issue_pending()` calls `start_pending_queue()`, which grabs or reuses a physical channel, moves pending descriptors to `chain_running`, writes the first descriptor address to hardware through the ops table, and enables the channel.
- Interrupts can be per-channel or demultiplexed from a shared line. The top-half only clears IRQ state and schedules the virtual-channel tasklet.
- `dma_do_tasklet()` handles completion:
  - for cyclic mode, it just invokes the callback on the cyclic first descriptor
  - for non-cyclic mode, it moves completed descriptors to a cleanup list until an `ENDIRQEN` boundary, marks the cookie complete, updates channel idle state, starts more pending work, invokes callbacks, and frees descriptors back to the pool.
- `mmp_pdma_tx_status()` computes residue by examining the currently running chain, comparing hardware source/destination pointers against descriptor ranges, and handling multi-transaction chains specially.
- `mmp_pdma_terminate_all()` disables the hardware channel, frees its physical mapping, destroys running and pending descriptor lists, and marks the channel idle.
- Remove unregisters OF DMA state, frees requested IRQs, and unregisters the dmaengine device.

## Dependencies
- Linux dmaengine core, DMA pools, OF DMA, optional clock/reset control, and platform data fallback.
- Hardware register layouts shared across Marvell and Spacemit variants, abstracted by `struct mmp_pdma_ops`.
- DT match table:
  - `"marvell,pdma-1.0"` for 32-bit mode
  - `"spacemit,k1-pdma"` for 64-bit LPAE mode

## Integration points
- Registers DMA capabilities `DMA_SLAVE`, `DMA_MEMCPY`, `DMA_CYCLIC`, and `DMA_PRIVATE`.
- Exposes slave and cyclic directions `DMA_MEM_TO_DEV` and `DMA_DEV_TO_MEM`; memcpy support is internal to the controller.
- OF clients use `mmp_pdma_dma_xlate()`, which assigns `drcmr` from the DMA spec argument.
- Platform data fallback exists for non-DT systems, including `dma_channels`.
- DMA mask selection is dynamic and tied directly to the selected ops table’s `dma_width`.

## Risks
- Physical-channel allocation and reclamation are dynamic; races or leaks in `lookup_phy()` / `mmp_pdma_free_phy()` would strand virtual channels.
- Residue calculation depends on live address registers and assumes descriptor ranges map linearly to current transfer progress; hardware quirks or flow-controlled peripherals could challenge that assumption.
- Cyclic mode reuses a callback-only tasklet path and never frees the circular chain until teardown, so client lifecycle discipline matters.
- `mmp_pdma_prep_slave_sg()` uses `sg_dma_len(sgl)` inside the SG loop when initializing `avail`, which looks suspicious because it ignores the current `sg` iterator and may under/over-process later segments.
- `terminate_all()` aggressively frees running descriptors after disabling the channel; correctness depends on the hardware truly stopping at that point.

## Test/build signals
- Build is enabled by the surrounding DMA subsystem and platform Kconfig, with OF and non-OF support paths present.
- Runtime signals include the log `initialized %d channels`, successful DMA pool allocation, and no IRQ request failures.
- Good tests should cover:
  - 32-bit and 64-bit descriptor formats
  - memcpy splitting over `PDMA_MAX_DESC_BYTES`
  - slave SG and cyclic callbacks
  - residue reporting during active transfers
  - shared IRQ versus per-channel IRQ topologies
