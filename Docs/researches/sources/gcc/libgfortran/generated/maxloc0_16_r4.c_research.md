# Research: sources/gcc/libgfortran/generated/maxloc0_16_r4.c

## Purpose
This generated runtime unit implements `MAXLOC` for `REAL(4)` arrays and returns the selected coordinates as `INTEGER(16)`. It provides unmasked, masked, and scalar-mask variants of the intrinsic implementation.

## Important APIs/Data Structures
- `maxloc0_16_r4`, `mmaxloc0_16_r4`, `smaxloc0_16_r4`.
- `gfc_array_r4` for source data, `gfc_array_i16` for the result, and `gfc_array_l1` for normalized masks.
- Floating-kind macros including `GFC_REAL_4_INFINITY`, `GFC_REAL_4_HUGE`, and `GFC_REAL_4_QUIET_NAN`.
- Descriptor and bounds helpers from `libgfortran.h`.

## Control Flow
- Validates that the source rank is positive, then allocates or checks the result descriptor.
- Collects extents and strides for generic multidimensional iteration; empty extents yield a zero result vector.
- Unmasked `maxloc0_16_r4` initializes the output to ones and seeds `maxval` to negative infinity or negative huge, with an optional NaN-aware bootstrap that finds the first acceptable baseline value before the steady-state loop.
- The steady-state comparison uses `>` for first-match semantics and `>=` when `back` requests the last matching maximum.
- `mmaxloc0_16_r4` normalizes any supported logical mask kind to byte-addressable form, keeps the result zero until a masked candidate appears, and only updates on selected elements.
- `smaxloc0_16_r4` delegates when the scalar mask is absent or true and otherwise returns zeros.

## Dependencies
- `libgfortran.h`, `<assert.h>`, `runtime_error`, `xmallocarray`, `bounds_iforeach_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`.

## Integration Points
- Consumed by compiler-generated lowering of floating `MAXLOC` for single-precision arrays.
- Shares the same generated control structure as `REAL(8)`, `REAL(10)`, `REAL(16)`, and `REAL(17)` siblings.

## Risks
- NaN-related bootstrap behavior depends on type macros and can be platform-sensitive.
- Result shape and mask shape checks are only active in bounds-checking builds.
- The generic traversal favors correctness and kind coverage over vectorized performance.
- Generator duplication makes isolated edits risky.

## Test/Build Signals
- Build-gated by `HAVE_GFC_REAL_4` and `HAVE_GFC_INTEGER_16`.
- No embedded tests; expected signal comes from libgfortran `MAXLOC` regressions covering NaNs, masks, empty arrays, and `back` semantics.
