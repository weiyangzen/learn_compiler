# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_ctx_masks.h

## Purpose
This header defines bitfields for the `ARC_FARM_KDMA_CTX` block, which describes one DMA transaction context for the ARC farm KDMA engine. It covers rate limiting, power loop control, multidimensional transfer sizing, offsets, base addresses, completion writeback, and commit semantics.

## Important APIs/data structures
- `ARC_FARM_KDMA_CTX_RATE_LIM_TKN_*`: separate read/write token bucket fields.
- `...PWRLP_*`: context-local power-loop data and enable control.
- `...TE_NUMROWS_*`, `...IDX_*`, `...IDX_INC_*`: context iteration and table indexing fields.
- `...CTRL_*`: main context-control fields.
- `...SRC_TSIZE_*`, `...SRC_STRIDE_*`, `...DST_TSIZE_*`, `...DST_STRIDE_*`: multidimensional transfer geometry.
- `...WR_COMP_ADDR_*`, `...WR_COMP_WDATA_*`: completion writeback target and payload.
- `...SRC_OFFSET_*`, `...DST_OFFSET_*`, `...SRC_BASE_*`, `...DST_BASE_*`: source/destination addressing.
- `...COMMIT_*`: activation field for the prepared context.

## Control flow
Expected usage sequence:
1. Build geometry and addressing fields from software-side DMA descriptors.
2. Program base, offset, and completion writeback registers.
3. Optionally tune read/write token limits and power-loop behavior.
4. Set the commit field to launch or publish the context.

## Dependencies
- Register offsets come from `arc_farm_kdma_ctx_regs.h`.
- AXUSER metadata is configured separately through `arc_farm_kdma_ctx_axuser_*`.
- Uses standard mask/shift composition helpers in the surrounding driver.

## Integration points
- Descriptor translation logic that maps high-level DMA jobs onto the KDMA context format.
- Completion handling code consuming the programmed writeback address/data pair.
- Performance tuning paths that shape rate limiting and multidimensional copy behavior.

## Risks
- The header exposes many similar `TSIZE` and `STRIDE` fields; dimensional ordering mistakes can corrupt memory.
- Address fields are split into low/high halves, creating a risk of inconsistent programming on 64-bit addresses.
- Commit semantics are external to the header, so premature commit before all fields are populated is a real integration hazard.

## Test/build signals
- Build signal: compile-time success verifies macro presence only.
- Runtime signal: multidimensional copy tests, completion writes, and rate-limited transfer behavior are the practical validation.
- Failure modes will often present as silent data corruption or truncated transfers rather than immediate faults.
