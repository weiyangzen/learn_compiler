# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_regs.h

## Purpose
This header is the register-offset map for the `ARC_FARM_KDMA_CTX` bank, the per-context DMA descriptor image consumed by the ARC farm KDMA engine.

## Important APIs/data structures
- Control and indexing: `mmARC_FARM_KDMA_CTX_RATE_LIM_TKN`, `...PWRLP`, `...TE_NUMROWS`, `...IDX`, `...IDX_INC`, `...CTRL`.
- Source geometry: `...SRC_TSIZE_0..4`, `...SRC_STRIDE_1..4`.
- Destination geometry: `...DST_TSIZE_0..4`, `...DST_STRIDE_1..4`.
- Completion path: `...WR_COMP_ADDR_HI/LO`, `...WR_COMP_WDATA`.
- Addressing: `...SRC_OFFSET_LO/HI`, `...DST_OFFSET_LO/HI`, `...SRC_BASE_LO/HI`, `...DST_BASE_LO/HI`.
- Activation: `mmARC_FARM_KDMA_CTX_COMMIT`.
- Address span: `0x4E8B860` through `0x4E8B8EC`, 36 registers.

## Control flow
The layout suggests a descriptor-style programming model:
1. Select or advance a context index.
2. Populate multidimensional source and destination parameters.
3. Program completion writeback and base/offset addresses.
4. Toggle `COMMIT` to make the context visible to hardware.

## Dependencies
- Field encodings are defined in `arc_farm_kdma_ctx_masks.h`.
- AXUSER attributes are split out to `arc_farm_kdma_ctx_axuser_regs.h`.
- Consumed by KDMA engine control code defined against `arc_farm_kdma_regs.h`.

## Integration points
- Higher-level command submission paths that lower copy/fill operations into a KDMA context image.
- Context-dump/debug utilities used when a DMA job stalls.
- Performance tuning of transfer dimensions, token limits, and completion signaling.

## Risks
- Register ordering mirrors a hardware descriptor; writing fields in the wrong context slot can corrupt an unrelated transfer.
- The file provides no explicit barriers or ownership rules, so software must serialize context updates externally.
- Adjacent low/high address registers make torn 64-bit updates possible if programming order is not respected.

## Test/build signals
- Build signal: straightforward macro-only header.
- Runtime signal: valid transfers, correct completion writes, and stable context status indicate correct use.
- Diagnostics should include register dumps before and after `COMMIT` to catch partially programmed contexts.
