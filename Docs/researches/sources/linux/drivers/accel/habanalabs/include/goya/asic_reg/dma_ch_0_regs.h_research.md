# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_0_regs.h

## Purpose
This auto-generated header defines the MMIO offsets for Goya DMA channel 0. It is the address map used to program channel-local transfer parameters, launch work, and inspect status.

## Important APIs/Data Structures
- Core configuration and completion registers from `mmDMA_CH_0_CFG0` through `mmDMA_CH_0_WR_COMP_WDATA`.
- Linear DMA registers `mmDMA_CH_0_LDMA_SRC_ADDR_*`, `mmDMA_CH_0_LDMA_DST_ADDR_*`, `mmDMA_CH_0_LDMA_TSIZE`, and `mmDMA_CH_0_COMIT_TRANSFER`.
- Status registers `mmDMA_CH_0_STS0..4` plus source/destination status snapshots.
- Read/write rate-limiter controls and `mmDMA_CH_0_CFG2`.
- Tensor DMA programming windows beginning at `mmDMA_CH_0_TDMA_CTL`, with five source-dimension groups and five destination-dimension groups.
- Terminal status register `mmDMA_CH_0_MEM_INIT_BUSY`.

## Control Flow
The intended sequence is explicit in the address layout: configure channel limits, optionally configure completion reporting, program linear or tensor transfer coordinates, write `COMIT_TRANSFER` to launch, and poll the status/busy registers until the transfer settles. Source and destination status snapshots support debugging of in-flight state.

## Dependencies
This offset map is designed to be used with `dma_ch_0_masks.h`, which defines the field packing. It also depends on the DMA block base address being correct in the caller's MMIO mapping.

## Integration Points
- Low-level DMA engine code for channel 0.
- Debug and dump code that snapshots DMA state after faults.
- Performance-control code using rate-limiter registers.

## Risks
- Tensor DMA consumes a large contiguous address range with repetitive patterns, making indexing mistakes likely.
- Mixing linear-DMA and tensor-DMA programming without proper mode control could launch malformed work.
- Status register interpretation depends on matching masks from the companion header.

## Test/Build Signals
Useful signals are successful compilation of channel-0 DMA code, register-dump readability during debug, and runtime evidence that launch, completion, rate limiting, and tensor geometry programming all behave as expected.
