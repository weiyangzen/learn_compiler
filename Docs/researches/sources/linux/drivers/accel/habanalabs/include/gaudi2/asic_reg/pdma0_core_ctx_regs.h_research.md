# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pdma0_core_ctx_regs.h

## Purpose
This header defines the per-context programming interface for the `PDMA0` DMA core. It contains the descriptor-like registers used to describe source/destination shapes, strides, offsets, completion writeback, indexing, and final commit of a DMA context.

## Important APIs/Data Structures
Important fields include rate limiting and power/performance knobs (`RATE_LIM_TKN`, `PWRLP`, `TE_NUMROWS`), context selection (`IDX`, `IDX_INC`), `CTRL`, multi-dimensional source and destination transfer sizes/strides (`SRC_TSIZE_*`, `SRC_STRIDE_*`, `DST_TSIZE_*`, `DST_STRIDE_*`), completion writeback address/data (`WR_COMP_ADDR_*`, `WR_COMP_WDATA`), base/offset pairs for source and destination, and the terminal `COMMIT` register.

## Control Flow
The implied sequence is descriptor construction in registers: choose the target context via `IDX`, populate control, source shape, destination shape, offsets, base addresses, and completion writeback fields, then issue `COMMIT` to hand the context to the DMA engine. `IDX_INC` suggests batched programming of adjacent contexts.

## Dependencies
This header relies on `pdma0_core_ctx_axuser_regs.h` for transaction metadata and `pdma0_core_regs.h`/`pdma0_core_masks.h` for engine-wide enable, outstanding limits, error handling, and status visibility. It is an inner programming surface of the broader PDMA block.

## Integration Points
PDMA submission code integrates here when building linear or multidimensional DMA transfers. Completion handlers also depend on the programmed writeback address/data fields to observe transfer completion.

## Risks
This is a descriptor programming surface, so field consistency matters. Bad transfer sizes or strides can generate memory corruption, wrong base/offset combinations can escape the intended buffer, and premature or repeated `COMMIT` writes can launch malformed work. Multi-dimensional transfers are especially sensitive to off-by-one errors.

## Test/Build Signals
Compile-time signal is only header inclusion. Runtime validation would come from successful DMA execution, correct destination data layout, proper completion writeback, and absence of PDMA configuration-error causes when contexts are committed.
