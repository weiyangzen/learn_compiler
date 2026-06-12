# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_csc_v.c

## Purpose
This file implements underlay/video color-space-conversion programming for the DCE11 transform/OPP path. It programs output CSC matrices, input CSC matrices, denormalization, and default or caller-supplied CSC adjustment modes.

## Important APIs and Data Structures
- Exports `dce110_opp_v_set_csc_default()` and `dce110_opp_v_set_csc_adjustment()`.
- Defines `global_color_matrix[]` for default output matrices across sRGB and YCbCr color spaces.
- Defines `struct input_csc_matrix` and `input_csc_matrix[]` for input conversion matrix selection.
- Uses internal enums `csc_color_mode` and `grph_color_adjust_option` to select bypass, predefined, or programmable CSC behavior.
- Uses `struct default_adjustment`, `struct out_csc_color_matrix`, `enum dc_color_space`, and `enum dc_color_depth`.

## Control Flow
Default CSC setup optionally searches `global_color_matrix[]` when hardware defaults are not forced, programs output matrix set A or B through `program_color_matrix_v()`, programs the input matrix with `program_input_csc()`, selects the active CSC mode in `configure_graphics_mode_v()`, and sets denormalization based on output color depth.

Manual CSC adjustment always programs the caller-provided matrix and selects programmable output CSC mode. Matrix programming alternates between hardware set A and set B based on the currently active mode, which lets the code update the inactive bank before switching modes.

## Dependencies
- Register headers `dce/dce_11_0_d.h`, `dce/dce_11_0_sh_mask.h`, and `dce/dce_11_0_enum.h`.
- Shared transform definitions from `dce110_transform_v.h`.
- Register access helpers from `dm_services.h`.
- Color conversion definitions from `basics/conversion.h`.

## Integration Points
- Called through the transform function table installed by `dce110_transform_v.c`.
- Works with the underlay color-management block, not the standard graphics OPP constructor in `dce110_opp_v.c`.
- Depends on stream/plane color-space decisions made by higher-level DC resource and pipe programming.

## Risks
- The visible source contains duplicate declarations or repeated tokens around matrix programming, which are build risks if present in the compiled tree.
- Several constants are marked TODO or described as underlay/Carrizo-specific; unsupported color spaces return false instead of falling back.
- `set_Denormalization()` notes that color depth may not be correct when called.
- Input CSC input type is hard-coded for 8.4 underlay assumptions, which is risky if later ASICs expose higher-bit-depth underlay surfaces.

## Test and Build Signals
- Build coverage requires compiling this file with DCE110 underlay transform support.
- Runtime validation should include sRGB bypass, YCbCr601/709 limited/full conversions, software CSC adjustment, and switching repeatedly between matrix set A and B.
- No tests were run for this research pass.
