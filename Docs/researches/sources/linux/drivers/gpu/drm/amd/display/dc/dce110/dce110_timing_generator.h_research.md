# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator.h

## Purpose
This header defines the shared DCE110 timing-generator object shape, trigger constants, timing limits, and the public API used by DCE110 plus derivative timing-generator implementations.

## Important APIs and Data Structures
- Defines GSL timing constants such as `VFLIP_READY_DELAY`, `HFLIP_READY_DELAY`, `HFLIP_CHECK_DELAY`, and `FLIP_READY_BACK_LOOKUP`.
- Defines `enum trigger_source_select` and `enum trigger_polarity_select` with hardware register values.
- Defines `struct dce110_timing_generator_offsets` and `struct dce110_timing_generator`.
- Provides `DCE110TG_FROM_TG()` container conversion.
- Declares construction, validation, timing programming, blanking/color, DRR, GSL, reset, VGA, CRC, scanout, interrupt, and helper functions.

## Control Flow
The header has no executable flow, but it shapes how derived files work: they embed `struct timing_generator`, fill register offsets, and install a function table that usually points back to many DCE110 helpers. Callers use the generic `timing_generator_funcs` interface, while generation-specific code can call these exported helpers directly.

## Dependencies
- Depends on `timing_generator.h` and graphics object IDs.
- Several declarations rely on DC core structures such as `dc_crtc_timing`, `drr_params`, `tg_color`, `crc_params`, and `dcp_gsl_params`.

## Integration Points
- Included by DCE110, DCE110 underlay, DCE60, and DCE120 timing-generator code.
- Provides the shared structure layout used by resource pools to allocate generation-specific timing generators.

## Risks
- The visible declaration for `dce110_timing_generator_enable_crtc_reset()` contains a duplicated `int source` token, which is a compile-risk signal in this source snapshot.
- The trigger enum values are hardware-specific; misuse by other generations can silently program invalid synchronization sources.
- The same struct carries DCE12 and DCE80/DCE60 fields, so constructors must initialize only the fields their callbacks expect.

## Test and Build Signals
- Build signal is successful inclusion by all timing-generator generation files.
- API compatibility is validated by matching function signatures between this header and implementations.
- No tests were run for this research pass.
