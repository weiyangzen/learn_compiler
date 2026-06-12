# Research: sources/linux/include/drm/drm_fixed.h

## Purpose
`drm_fixed.h` provides fixed-point arithmetic helpers used by DRM code that cannot use floating point in kernel space.

## Important APIs/Data Structures
`fixed20_12` is a 20.12 fixed-point union with macros for constants, multiplication, truncation, fraction extraction, floor, ceil, and division. The 32.32 fixed-point family defines `DRM_FIXED_POINT`, `DRM_FIXED_ONE`, masks, epsilon, conversion helpers, `drm_fixp_msbset()`, `drm_fixp_mul()`, `drm_fixp_div()`, `drm_fixp_from_fraction()`, and `drm_fixp_exp()`. Q4 helpers convert to/from integer and expose `FXP_Q4_FMT`/`FXP_Q4_ARGS`.

## Control Flow
Callers convert integers or fractions into fixed-point values, perform multiplication/division with overflow-aware shifting, round or truncate back to integers, and format Q4 values for diagnostics.

## Dependencies
It includes `linux/math64.h`, `linux/types.h`, and `linux/wordpart.h` for 64-bit arithmetic, type aliases, and low-word extraction.

## Integration Points
It is used by display math paths such as scaling, color, timing, or bandwidth calculations that need fractional precision.

## Risks
Division by zero is not guarded in the inline helpers. Signed overflow and precision loss are possible if inputs exceed expected ranges. 20.12 and 32.32 helpers use different representations and must not be mixed accidentally.

## Test/Build Signals
Unit tests should cover positive/negative conversions, rounding, floor/ceil, multiplication/division near limits, fraction conversion, exponential approximation, and Q4 formatting. Build signals include 32-bit and 64-bit architecture coverage for `do_div` and `div64_*` use.
