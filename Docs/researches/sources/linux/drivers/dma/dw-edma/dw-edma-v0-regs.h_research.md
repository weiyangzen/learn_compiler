# Research: sources/linux/drivers/dma/dw-edma/dw-edma-v0-regs.h

## Purpose
- Defines the complete register layout and descriptor format for DesignWare eDMA v0 legacy and unrolled register maps.
- Supplies the symbolic constants and packed structs that backend code uses for MMIO and linked-list programming.

## Important APIs/Data Structures
- Bit masks such as `EDMA_V0_DONE_INT_MASK`, `EDMA_V0_ABORT_INT_MASK`, `EDMA_V0_CH_STATUS_MASK`, and `EDMA_V0_DOORBELL_CH_MASK` drive interrupt and status decoding.
- `struct dw_edma_v0_regs`, `struct dw_edma_v0_legacy`, `struct dw_edma_v0_unroll`, `struct dw_edma_v0_ch`, and `struct dw_edma_v0_ch_regs` describe the controller MMIO layout.
- `struct dw_edma_v0_lli` and `struct dw_edma_v0_llp` describe the on-memory linked-list item and link-pointer records written by the backend.

## Control Flow
- The header itself is declarative, but it encodes how the backend can select between legacy viewport access and unrolled per-channel access.
- Descriptor-writing helpers in the backend rely on these packed structures to place control words, transfer size, addresses, and LLP pointers at the exact hardware offsets expected by the engine.

## Dependencies
- Depends on generic DMA Engine types and bitfield helpers used by the backend implementation.
- Assumes the hardware register map documented by Synopsys for eDMA v0 class controllers.

## Integration Points
- Included by `dw-edma-v0-core.c` and `dw-edma-v0-debugfs.c`, so both execution and observability layers depend on its exact layout.
- The common core indirectly depends on the correctness of `EDMA_LL_SZ`-related descriptor sizing via these structure definitions.

## Risks
- Packed hardware structs are ABI-critical; even a minor field reorder would break DMA execution.
- Several arrays and offsets intentionally cover both write and read engines, so copy/paste mistakes here could corrupt one direction only and be harder to detect.
- Legacy and unroll register shapes coexist in the same union, making incorrect mode interpretation especially dangerous.

## Test/Build Signals
- Compile success is necessary but weak; the stronger signal is correct runtime interrupt decoding and LL descriptor consumption.
- Debugfs register dumps and successful transfers across both legacy and unroll modes are practical validation points.
