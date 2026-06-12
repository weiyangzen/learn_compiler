# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce60/dce60_timing_generator.c

## Purpose
This file implements the DCE6 timing-generator wrapper. It inherits most behavior from the DCE110 timing generator but overrides pixel-duration programming, advanced request handling, TG-enabled checks, and CRC configuration behavior for older DCE6 hardware.

## Important APIs and Data Structures
- Exports `dce60_timing_generator_construct()`.
- Defines DCE6 per-instance `reg_offsets[]` for CRTC and DCP blocks.
- Defines a `dce60_tg_funcs` vtable composed mostly of DCE110 functions with DCE6-specific overrides.
- Uses `struct dce110_timing_generator` as the common object storage and stores both caller-provided offsets and derived DCE6 offsets.

## Control Flow
`program_timing()` programs DMIF pixel duration when bypassing VBIOS and then delegates to `dce110_tg_program_timing()`. `program_pix_dur()` computes pixel duration from `pix_clk_100hz` and writes `DPG_PIPE_ARBITRATION_CONTROL1`.

`dce60_timing_generator_enable_advanced_request()` programs advanced start-line position and `CRTC_PREFETCH_EN` based on the sum of vsync width and front porch. CRC configuration only checks that the TG is enabled; DCE6 lacks `CRTC_CRC_CNTL`, so no CRC registers are programmed. Construction fills IDs, offsets, function table, BIOS pointer, and DCE110-compatible timing limits.

## Dependencies
- DCE6 register headers and shared DCE110 timing-generator declarations.
- `div_u64()` for pixel-duration calculation.
- Generic timing-generator and DC context structures.

## Integration Points
- Added to builds by `dce60/Makefile`.
- Reuses DCE110 mode set, blanking, GSL, DRR, test-pattern, vertical interrupt, and CRC read helper entries through the vtable.
- Resource code supplies offsets for the selected DCE6 instance.

## Risks
- `enable_advanced_request()` accepts an `enable` argument but does not use it because DCE6 lacks the DCE110 legacy requestor bit.
- `get_crc` points to DCE110 readback even though `configure_crc` says DCE6 has no CRC control register, so CRC callers may get inconsistent behavior.
- `reg_offsets[]` has six entries; constructor assumes `instance` is within range.
- Older hardware differences mean inherited DCE110 callbacks require careful compatibility review.

## Test and Build Signals
- Build signal is successful compilation through `dce60/Makefile` and linkage against DCE110 timing helpers.
- Runtime validation should include DCE6 mode set with direct timing, pixel-duration register programming, advanced request/prefetch behavior, blanking, DRR, and TG-enabled checks.
- No tests were run for this research pass.
