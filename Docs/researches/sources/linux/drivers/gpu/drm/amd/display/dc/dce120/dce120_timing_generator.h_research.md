# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.h

## Purpose
This header declares the DCE120 timing-generator constructor while reusing the DCE110 timing-generator object layout.

## Important APIs and Data Structures
- Declares `dce120_timing_generator_construct(struct dce110_timing_generator *tg110, struct dc_context *ctx, uint32_t instance, const struct dce110_timing_generator_offsets *offsets)`.
- Includes `timing_generator.h`, graphics object IDs, and `dce110/dce110_timing_generator.h`.

## Control Flow
No runtime flow is present. The declaration lets DCE120 resource code allocate a DCE110-shaped timing-generator object and initialize it with DCE120 callbacks and limits.

## Dependencies
- Depends directly on the shared DCE110 timing-generator header for object and offset definitions.
- Implementation depends on DCE12 SOC15 register headers.

## Integration Points
- Used by DCE120 resource construction.
- Bridges the common timing-generator abstraction to a generation-specific SOC15 implementation.

## Risks
- Because DCE120 reuses `struct dce110_timing_generator`, any layout changes in the shared struct affect this generation.
- Callers must provide correct SOC15 offsets; the header does not encode offset validation.

## Test and Build Signals
- Build signal is successful inclusion by DCE120 resource code and implementation signature match.
- Runtime signal is construction of a DCE120 TG with the DCE120 vtable and DCE12 timing limits.
- No tests were run for this research pass.
