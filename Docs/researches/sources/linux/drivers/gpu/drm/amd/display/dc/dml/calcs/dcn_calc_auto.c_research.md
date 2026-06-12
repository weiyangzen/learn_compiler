# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/calcs/dcn_calc_auto.c

## Purpose
This file contains generated-style DCN bandwidth and display-mode calculations described by comments as hardware-provided formula code. It mutates `struct dcn_bw_internal_vars` through phases for scaler setup, mode support/system configuration, display pipe configuration, and clock/watermark/performance calculation.

## Important APIs/data structures
- `scaler_settings_calculation(struct dcn_bw_internal_vars *v)` computes horizontal/vertical ratios and scaler taps, including chroma taps.
- `mode_support_and_system_configuration(struct dcn_bw_internal_vars *v)` evaluates scale, pixel format, bandwidth, writeback, reordering buffer, display IO, DPP/dispclk, voltage-state, and immediate-flip support.
- `display_pipe_configuration(struct dcn_bw_internal_vars *v)` chooses the final DISPCLK:DPPCLK ratio, DPP allocation, swath dimensions, and DET buffer splits.
- `dispclkdppclkdcfclk_deep_sleep_prefetch_parameters_watermarks_and_performance_calculation(struct dcn_bw_internal_vars *v)` computes final clocks, return bandwidth, urgent/stutter/PTE/meta watermarks, prefetch values, deep-sleep clocks, and performance-related outputs.
- The central data structure is `struct dcn_bw_internal_vars`, whose many arrays are read and written in place.

## Control flow
The expected caller supplies a fully populated `dcn_bw_internal_vars` object, then invokes these phases in model order. Each function iterates over active planes and voltage/state candidates, derives intermediate bandwidth and geometry values, records yes/no support flags, and eventually chooses final voltage, clock, DPP, swath, watermark, and prefetch outputs. The code uses formulas directly rather than decomposed helper abstractions.

## Dependencies
The file includes `dm_services.h`, `dcn_calc_auto.h`, and `dcn_calc_math.h`. It depends on DML enums/constants and math helpers such as `dcn_bw_min2`, `dcn_bw_max2`, `dcn_bw_max3`, `dcn_bw_ceil2`, `dcn_bw_floor2`, and `dcn_bw_pow`.

## Integration points
The functions are part of the DML/DCN bandwidth model used by display mode validation and programming. Their outputs feed decisions about mode support, voltage level, display clocks, DPP count, DET allocation, prefetch timing, stutter efficiency, urgent latency, and watermarks.

## Risks
The file explicitly warns that it is hardware-provided formula code and should remain as-is unless clearly wrong. Risks include division by zero if callers provide invalid timing or ratios, array bounds if `number_of_active_planes` exceeds model limits, floating-point precision changes, and regressions from style refactors that alter formula order or rounding. Many calculations rely on units being consistent across MHz, kHz-like pixel clocks, bytes, microseconds, and GB/s.

## Test/build signals
Build requires floating-point flags from the DML Makefile. Validation signals include stable mode-support decisions versus known-good DML outputs, expected voltage/clock selections, no NaN propagation into final watermarks, and successful display mode enumeration for single-plane, multi-plane, DCC, PTE, writeback, interlace, YUV420, and immediate-flip cases.
