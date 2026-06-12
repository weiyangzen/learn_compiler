# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce60/dce60_timing_generator.h

## Purpose
This header declares the DCE6 timing-generator constructor and documents that DCE6 inherits from the DCE11 timing-generator implementation.

## Important APIs and Data Structures
- Declares `dce60_timing_generator_construct(struct dce110_timing_generator *tg, struct dc_context *ctx, uint32_t instance, const struct dce110_timing_generator_offsets *offsets)`.
- Includes the generic timing-generator contract and graphics object IDs.

## Control Flow
The header has no executable flow. It provides the construction entry point used to bind a DCE110-shaped timing-generator object to DCE6-specific callbacks.

## Dependencies
- Depends on `struct dce110_timing_generator` and `struct dce110_timing_generator_offsets` being visible to consumers, usually from the shared DCE110 header.
- Implementation depends on DCE6 register definitions and DCE110 helper functions.

## Integration Points
- Used by DCE60 resource construction.
- Bridges older DCE6 hardware into the shared AMD DC timing-generator abstraction.

## Risks
- The header itself does not include the DCE110 timing-generator header, so include order must provide the shared type definitions.
- The inheritance comment is important: callers should expect many callbacks to have DCE110 behavior, with only selected DCE6 overrides.

## Test and Build Signals
- Build signal is successful compilation of DCE60 resources including this header with DCE110 types already declared.
- Runtime signal is construction of a DCE6 TG with DCE6 overrides installed.
- No tests were run for this research pass.
