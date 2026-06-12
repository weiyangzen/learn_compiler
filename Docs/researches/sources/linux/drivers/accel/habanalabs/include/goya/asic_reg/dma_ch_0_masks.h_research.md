# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_0_masks.h

## Purpose
This auto-generated header defines bitfield masks and shifts for the Goya `DMA_CH_0` block. It is the semantic description of how channel 0 linear DMA and tensor DMA registers are packed.

## Important APIs/Data Structures
- Queue-depth and buffering fields: `DMA_CH_0_CFG0_*` and `DMA_CH_0_CFG1_*`.
- Error and completion message address/data fields for read and write completion paths.
- Linear DMA programming fields for source, destination, and transfer size.
- `DMA_CH_0_COMIT_TRANSFER_*` flags, which are the core execution control bits: completion enables, no-snoop, source/destination increment disable, memset mode, tensor mode, and a high control field.
- Runtime status fields: `DMA_CH_0_STS0_*` through `DMA_CH_0_STS4_*`.
- Rate limiter fields for read and write traffic.
- `DMA_CH_0_CFG2_FORCE_WORD` and `DMA_CH_0_TDMA_CTL_DTYPE` for transfer shaping.
- Tensor DMA region fields for five source dimensions and five destination dimensions: ROI base, ROI size, valid elements, start offset, and stride.
- `DMA_CH_0_MEM_INIT_BUSY_*` status fields at the tail of the block.

## Control Flow
Callers compose fields, write addresses and sizes, choose linear or tensor mode, and assert the commit register to launch a transfer. Status and completion fields are then polled or consumed to observe progress. Tensor mode extends this with multi-dimensional source and destination geometry setup before commit.

## Dependencies
The masks pair directly with the offsets in `dma_ch_0_regs.h`. They also assume consumer code understands the DMA engine's protocol for completion writes, tensor dimensions, and rate limiting.

## Integration Points
- DMA submission paths for host or device copies.
- Tensor-layout aware data movers.
- Completion signaling and error reporting code.
- Throughput tuning via outstanding and rate-limit fields.

## Risks
- Wide raw 32-bit geometry fields accept almost any value, so invalid shapes are easy to encode.
- The launch register is spelled `COMIT`, so wrapper code must not "fix" the name inconsistently.
- Completion-write side effects and increment-disable flags can cause subtle data corruption if misused.

## Test/Build Signals
Build success verifies macro availability. Stronger evidence comes from successful linear-copy tests, tensor-stride tests across several dimensions, completion interrupt or doorbell validation, and negative tests for misaligned or oversized transfers.
