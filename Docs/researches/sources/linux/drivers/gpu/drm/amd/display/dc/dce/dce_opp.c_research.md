# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_opp.c

## Purpose
`dce_opp.c` implements the DCE output pixel processor formatter path. It programs truncation, spatial dithering, temporal dithering, clamping, pixel encoding, dynamic expansion, YCbCr 4:2:0 formatter memory, and 4:2:0 resync FIFO state through `struct opp_funcs`.

## Important APIs/Data Structures
- Public callbacks: `dce110_opp_program_bit_depth_reduction()`, `dce110_opp_program_clamping_and_pixel_encoding()`, `dce110_opp_set_dyn_expansion()`, `dce110_opp_program_fmt()`, and `dce110_opp_destroy()`.
- Private programming helpers: `set_truncation()`, SI-only `dce60_set_truncation()`, `set_spatial_dither()`, `set_temporal_dither()`, `set_pixel_encoding()`, SI-only `dce60_set_pixel_encoding()`, `program_formatter_420_memory()`, and `program_formatter_reset_dig_resync_fifo()`.
- Clamping helper: `dce110_opp_set_clamping()` plus SI-only `dce60_opp_set_clamping()`.
- Function tables: base `funcs` and SI-only `dce60_opp_funcs`.
- Constructors: `dce110_opp_construct()` and SI-only `dce60_opp_construct()`.

## Control Flow
Construction binds the generic `output_pixel_processor` base to the proper function table and stores register, shift, and mask tables. `dce110_opp_program_fmt()` is the main formatting sequence: if the target encoding is YCbCr420, power/configure formatter memory first; then program bit-depth reduction; then program clamping and pixel encoding; finally reset/poll the 420 resync FIFO for YCbCr420.

Bit-depth reduction first disables prior truncation/dither state, then enables requested truncation, spatial dither, and temporal dither based on `bit_depth_reduction_params`. Clamping clears clamp state and selects full, limited, or programmable ranges. Pixel encoding resets to 4:4:4/RGB-like defaults and then selects 4:2:2 or 4:2:0 modes when requested.

## Dependencies
- Includes `dm_services.h`, `basics/conversion.h`, `dce_opp.h`, and `reg_helper.h`.
- Uses generic OPP parameter types from `opp.h` and display enums from `dc_types.h`/`core_types.h`.
- Uses register helper macros `REG_UPDATE`, `REG_SET`, `REG_GET`, `REG_WRITE`, and `REG_WAIT`.
- SI-only DCE60 behavior depends on `CONFIG_DRM_AMD_DC_SI`.

## Integration Points
- Output timing/stream programming calls this through `struct output_pixel_processor` callbacks.
- Formatter decisions depend on color depth, pixel encoding, clamping range, and signal type supplied by stream/resource code.
- YCbCr420 operation depends on `FMT_MEMORY` registers declared in `dce_opp.h` and on phase-lock polling in `FMT_CONTROL`.
- DCE60 uses separate callbacks because some formatter bitfields and clamp component registers are unavailable.

## Risks
- The code relies on mask presence for optional fields such as `FMT_CBCR_BIT_REDUCTION_BYPASS` and spatial dither frame counter controls; incorrect masks can skip required setup or write invalid fields.
- YCbCr420 paths call `program_formatter_420_memory()` and resync polling; using those paths on a generation without valid `CONTROL`/420 fields would be unsafe.
- DCE60 programmable clamping does not program component lower/upper registers, so behavior differs from newer DCE.
- Temporal dithering explicitly skips 10bpc frame modulation; callers expecting 10bpc temporal dither will get no-op behavior.
- The file has many hardware magic values for dither/clamp/dynamic expansion; mistakes are likely to appear as color quality or range issues rather than clean failures.

## Test/Build Signals
- Compile coverage should include both base and SI DCE60 function tables.
- Runtime validation should cover RGB, YCbCr422, and YCbCr420 encodings; full/limited/programmatic clamping; 6/8/10/12-bit color depths; spatial and temporal dither settings; and HDMI/DP dynamic expansion.
- `REG_WAIT` on `FMT_420_PIXEL_PHASE_LOCKED` is an important runtime signal for 4:2:0 formatter correctness.
