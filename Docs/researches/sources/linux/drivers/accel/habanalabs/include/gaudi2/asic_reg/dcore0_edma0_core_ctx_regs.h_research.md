# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_core_ctx_regs.h

## Purpose
This header is the per-context descriptor map for `DCORE0_EDMA0_CORE`, the EDMA0 DMA-core context image in DCORE0.

## Important APIs/data structures
- Context control and indexing: `mmDCORE0_EDMA0_CORE_CTX_RATE_LIM_TKN`, `...PWRLP`, `...TE_NUMROWS`, `...IDX`, `...IDX_INC`, `...CTRL`.
- Source geometry: `...SRC_TSIZE_0..4`, `...SRC_STRIDE_1..4`.
- Destination geometry: `...DST_TSIZE_0..4`, `...DST_STRIDE_1..4`.
- Completion writeback: `...WR_COMP_ADDR_HI/LO`, `...WR_COMP_WDATA`.
- Addressing: `...SRC_OFFSET_LO/HI`, `...DST_OFFSET_LO/HI`, `...SRC_BASE_LO/HI`, `...DST_BASE_LO/HI`.
- Activation: `mmDCORE0_EDMA0_CORE_CTX_COMMIT`.
- Address span: `0x41CB860` through `0x41CB8EC`, 36 registers.

## Control flow
The pattern mirrors other DMA context banks:
1. Select a context index.
2. Fill in multidimensional source/destination sizes and strides.
3. Set base addresses, offsets, and completion writeback data.
4. Commit the context for EDMA execution.

## Dependencies
- Per-field masks are likely analogous to `arc_farm_kdma_ctx_masks.h`, but no EDMA0-specific ctx mask header is listed in the work item.
- AXUSER metadata is split to `dcore0_edma0_core_ctx_axuser_regs.h`.
- Consumed by the top-level EDMA0 core block in `dcore0_edma0_core_regs.h`.

## Integration points
- EDMA0 descriptor submission paths.
- Completion and debug tooling that snapshots context state.

## Risks
- The close structural match with KDMA and other EDMA context banks makes cross-engine copy/paste bugs likely.
- 64-bit address pairs and late commit semantics require careful ordering by the caller.

## Test/build signals
- Build signal: macro-only.
- Runtime signal: correct transfer geometry, completion writes, and stable context commit behavior.
