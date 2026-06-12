# Research: sources/linux/drivers/dma/loongson/loongson1-apb-dma.c

## Purpose
`loongson1-apb-dma.c` implements the Loongson-1 APB DMA controller as a `virt-dma`-based slave DMA engine. It builds linked-list items in DMA-coherent memory, supports scatter-gather and cyclic transfers, and exposes one DMAengine virtual channel per hardware IRQ/channel.

## Important APIs/Data Structures
- Core objects: `struct ls1x_dma`, `struct ls1x_dma_chan`, `struct ls1x_dma_desc`, and `struct ls1x_dma_lli`.
- Descriptor builders: `ls1x_dma_prep_lli()`, `ls1x_dma_prep_slave_sg()`, and `ls1x_dma_prep_dma_cyclic()`.
- Runtime hooks: `ls1x_dma_issue_pending()`, `ls1x_dma_pause()`, `ls1x_dma_resume()`, `ls1x_dma_terminate_all()`, `ls1x_dma_tx_status()`, and `ls1x_dma_irq_handler()`.
- Resource/lifecycle functions: `ls1x_dma_alloc_chan_resources()`, `ls1x_dma_free_chan_resources()`, `ls1x_dma_chan_probe()`, and `ls1x_dma_probe()`.

## Control Flow
- Probe counts IRQs to determine channel count, allocates a flexible `struct ls1x_dma`, fills the DMAengine capability table, initializes each virtual channel, registers the DMAengine device, and then registers an OF DMA controller using channel IDs.
- Channel resource allocation requests the IRQ, creates a pool for LLIs, and allocates a coherent buffer used to query the current LLI during pause/residue tracking.
- Prep paths allocate a software descriptor, populate one LLI per SG entry or period, and for cyclic transfers close the list back to the first descriptor.
- `issue_pending()` looks at the next queued `virt-dma` descriptor and starts hardware from the first LLI physical address.
- IRQ completion either triggers `vchan_cyclic_callback()` for cyclic transfers or completes and removes the current descriptor for one-shot work.
- Pause saves the current LLI via a query register and stops hardware; resume restarts from the saved LLI.

## Dependencies
- Uses DMAengine, `virt-dma`, DMA pools/coherent memory, OF DMA translation, platform IRQ naming (`ch0`, `ch1`, ...), and polling helpers from `iopoll.h`.
- Assumes aligned DMA buffers according to `is_dma_copy_aligned()`.

## Integration Points
- Exposes `DMA_SLAVE` capability with segment-granularity residue reporting.
- OF clients acquire channels via `of_dma_xlate_by_chan_id`.
- The driver relies on per-channel shared IRQs and tasklet support inherited from `virt-dma`.

## Risks
- LLI allocation and cleanup are manual; partial prep failures must release every pooled descriptor or memory leaks accumulate.
- Residue reporting depends on successfully querying and matching the current LLI against the software list, which is fragile if hardware/state diverges.
- Pause/resume assumes the queried current LLI can be safely restarted, which may not cover all peripheral-side edge cases.

## Test/Build Signals
- No embedded self-test exists; runtime validation is by successful IRQ-driven completion of SG and cyclic transfers.
- Build signals include successful linkage against `virt-dma`, `iopoll`, and OF DMA infrastructure.
- Probe-time sanity includes validating IRQ count against `LS1X_DMA_MAX_CHANNELS`.
