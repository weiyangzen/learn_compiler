# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_4_regs.h

## Purpose
This header provides the memory-mapped register definitions for DMA channel 4. It is the channel-4 instance of the same DMA-channel prototype used by channel 3, but it lives at a different base address in the ASIC map.

## Important APIs/data structures
The public surface is the `mmDMA_CH_4_*` constant set. The register bank covers global configuration (`CFG0..CFG2`), error-message and read/write completion reporting, linear DMA source/destination programming, `COMIT_TRANSFER`, detailed status registers, read/write rate limiting, tensor-DMA control, five source ROI descriptors, five destination ROI descriptors, and `MEM_INIT_BUSY`.

## Control flow
The header encodes a write-then-observe control model. A driver configures completion reporting, writes LDMA or TDMA source/destination state, commits the transaction, then polls or services completion via the status registers. The TDMA path requires programming multidimensional source and destination descriptors in order before the control register causes hardware to interpret them as a tensor transfer.

## Dependencies
The file is auto-generated and self-contained, but it is consumed indirectly through `goya_regs.h`. `goya_blocks.h` supplies the enclosing base address `mmDMA_CH_4_BASE`, maximum offset, section size, and nearby CoreSight/monitor blocks associated with this engine.

## Integration points
Channel 4 pairs naturally with `dma_qm_4_regs.h`, whose command processor can carry DMA work toward this execution block. It also depends on the wider DMA interconnect policy defined by `dma_macro_*` and `dma_nrtr_*`, and on convenience masks from `goya_masks.h` that stop, idle-check, or enable DMA queue-manager infrastructure.

## Risks
Like channel 3, this file has no bitfield metadata, so callers must know register semantics externally. Copy-paste mistakes between channel instances are a realistic risk because the programming model is nearly identical while only addresses differ. Any mismatch between queue-manager instance selection and channel register base selection can direct work at the wrong engine.

## Test/build signals
Compile-time evidence is successful macro resolution via `goya_regs.h`. Runtime signals are the same status and snapshot registers exposed here: `STS0..STS4`, `SRC_*_STS`, `DST_*_STS`, rate-limit state, and `MEM_INIT_BUSY`. Those registers are the visible checkpoints for sequencing, transfer progress, and initialization state.
