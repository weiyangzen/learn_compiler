# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/dispc_coefs.c

## Purpose
This file provides the DISPC scaler FIR coefficient tables used by video overlays and writeback. It maps a fixed-point scaling increment to one of several precomputed 3-tap or 5-tap coefficient tables and returns the selected `struct dispc_coef` array to the DISPC register programming code.

## Important APIs/Data Structures
- `coef3_M*` tables contain 3-tap coefficients for increment bands M8 through M32, plus special upscaling selections.
- `coef5_M*` tables contain matching 5-tap coefficients for the same bands.
- Each table contains eight phases, matching the eight FIR coefficient register slots programmed by DISPC.
- `struct dispc_coef` comes from `dispc.h` and stores the coefficient components `hc4_vc22`, `hc3_vc2`, `hc2_vc1`, `hc1_vc0`, and `hc0_vc00`.
- `dispc_ovl_get_scale_coef(int inc, int five_taps)` is the exported lookup routine consumed by `dispc.c`.

## Control Flow
`dispc_ovl_get_scale_coef()` first converts the caller's FIR increment from the DISPC fixed-point domain by dividing `inc` by 128. It then walks a descending list of increment bands. The first band whose `Mmin <= inc <= Mmax` selects either the 5-tap or 3-tap table depending on `five_taps`. If no band matches, the function returns `NULL`; the caller logs an error and skips coefficient programming for that setup attempt.

## Dependencies
The file depends only on kernel utility definitions from `<linux/kernel.h>` and the OMAP DSS/DISPC headers for `ARRAY_SIZE` context and `struct dispc_coef`. Its output is interpreted by `dispc_ovl_set_scale_coef()` in `dispc.c`, which packs coefficient fields into horizontal, horizontal/vertical, and vertical FIR registers.

## Integration Points
The main integration point is `dispc_ovl_set_scale_coef()` during overlay scaling setup. Horizontal coefficients are always selected with 5-tap tables in that caller, while vertical coefficients follow the chosen scaler mode. RGB/Y and separate UV paths can both use these returned tables, with the write target determined by the color component and hardware support for separate UV FIR registers.

## Risks
The `inc / 128` banding assumes the caller passes the same fixed-point increment scale used by DISPC (`1024 * input / output`). Changing the increment scale or integer rounding can select a visibly different filter. The tables are hardware-tuned constants; small edits can cause blur, ringing, blockiness, or scaler instability. A lookup returning `NULL` leaves the caller unable to program coefficients, so unsupported increment ranges must be caught in scaling validation before scanout. The `five_taps` parameter is an `int` used as a boolean, so nonzero values all select 5-tap tables.

## Test/Build Signals
Build signals include successful linkage of `dispc_ovl_get_scale_coef()` with `dispc.c`. Runtime signals include successful scaled overlay setup without "failed to find scale coefs" errors, correct visual quality for upscaling and downscaling bands, stable YUV/NV12 chroma resampling, and no scaler-related sync loss when switching between 3-tap and 5-tap modes.
