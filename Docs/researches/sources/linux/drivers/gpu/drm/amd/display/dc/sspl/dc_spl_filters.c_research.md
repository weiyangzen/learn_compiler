# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_filters.c

## Purpose
This file provides a small generic SSPL filter-format conversion helper. It converts scaler filter coefficients from S1.10 fixed-point representation to S1.12 representation.

## Important APIs/Data Structures
- `convert_filter_s1_10_to_s1_12(const uint16_t *s1_10_filter, uint16_t *s1_12_filter, int num_taps)` is the sole function.
- `NUM_PHASES_COEFF` from the header defines 33 coefficient phases.

## Control Flow
The function calculates `num_entries = NUM_PHASES_COEFF * num_taps`, then loops over every entry and multiplies each S1.10 coefficient by 4 to produce S1.12 output.

## Dependencies
The file includes `dc_spl_filters.h` for the declaration and phase count. It depends on callers providing valid source and destination buffers sized for `NUM_PHASES_COEFF * num_taps` coefficients.

## Integration Points
This helper can be used by SSPL filter table preparation code when hardware expects S1.12 coefficients but source tables are authored in S1.10. The listed files do not show a direct caller, but the function is built as part of the SSPL component.

## Risks
There are no null, bounds, or overflow checks. Incorrect `num_taps` or undersized buffers can overrun memory. Multiplication by four assumes coefficients fit in `uint16_t` after conversion; callers must avoid values that would wrap.

## Test/Build Signals
Build signals are successful compilation with `dc_spl_filters.h`. Unit-style signals include known S1.10 inputs converting exactly to four-times values, correct entry count for each tap value, and no writes beyond the expected output span under instrumentation.
