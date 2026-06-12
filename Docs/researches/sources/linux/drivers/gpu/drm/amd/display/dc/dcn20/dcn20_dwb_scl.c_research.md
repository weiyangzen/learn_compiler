# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn20/dcn20_dwb_scl.c

## Purpose
This file programs DCN2 writeback scaler ratios, phases, tap counts, and coefficient RAM entries for luma and chroma horizontal/vertical filtering.

## Important APIs/Data Structures
The exported helpers are `dwb_program_horz_scalar()` and `dwb_program_vert_scalar()`. Internally it contains 16-phase coefficient tables for 3 through 12 taps and ratio bands, plus selectors such as `wbscl_get_filter_coeffs_16p()` and the RAM writer `wbscl_set_scaler_filter()`. Inputs include `struct dcn20_dwbc`, `struct scaling_taps`, `struct fixed31_32`, and `enum dwb_subsample_position`.

## Control Flow
Filter selection chooses a table based on tap count and scale ratio: upscale, below 4/3, below 5/3, or larger. The RAM writer iterates half the phases plus the midpoint and writes even/odd tap pairs. Horizontal programming computes source/destination ratio, writes the ratio and tap counts, calculates luma and chroma initial phases, writes phase registers, picks luma and chroma filters, and loads coefficient RAM. Vertical programming mirrors that flow and adjusts chroma phase for cosited subsampling.

## Dependencies
The implementation depends on DC fixed-point helpers, the generic 2-tap filter provider, `reg_helper` macros, and the register/mask definitions from `dcn20_dwb.h`.

## Integration Points
`dcn20_dwb.c` calls these functions from `dwb2_set_scaler()` after output size and WBSCL mode setup. The functions program the same DWB instance through the `dcn20_dwbc` register table.

## Risks
Tap counts outside 1 through 12 trigger a debug break. The chroma filter selector passes a transformed ratio expression that must remain meaningful to filter selection. Ratio saturation at a floor of 8 writes all ones. Bad source/destination dimensions can divide incorrectly before this layer.

## Test/Build Signals
Build requires all WBSCL coefficient fields and fixed-point helpers. Runtime validation should cover 1-tap bypass, 2-tap table use, 3-12 tap filters, upscale/downscale ratios, cosited versus non-cosited chroma, and coefficient RAM conflict/overflow status.
