# Research: sources/gcc/libgfortran/generated/maxloc1_4_r16.c

## Purpose
This file provides the `REAL(16) -> INTEGER(4)` specialization of generated `MAXLOC`. It reduces `gfc_array_r16` inputs along a selected dimension and emits one-based maximum locations in a rank-reduced `gfc_array_i4`, with support for `BACK` and both mask forms.

## Important APIs/data structures
- `maxloc1_4_r16(...)` is the unmasked reducer.
- `mmaxloc1_4_r16(...)` handles logical array masks.
- `smaxloc1_4_r16(...)` handles scalar logical masks.
- `gfc_array_r16` and `gfc_array_i4` descriptors are manipulated through `GFC_DESCRIPTOR_*` helpers and `GFC_DIMENSION_SET`.
- Local arrays `count`, `extent`, `sstride`, `dstride`, and `mstride` implement the rank-reduced iteration pattern.

## Control flow
The plain path zero-bases and validates `DIM`, computes the reduced dimension's extent and stride, then allocates or validates the destination descriptor. It walks each outer slice, seeds `maxval` from `-GFC_REAL_16_INFINITY` or `-GFC_REAL_16_HUGE`, and stores the one-based position of the best candidate, with zero used for empty reductions. `BACK` selects `>=` for last-maximum behavior and `>` for first-maximum behavior. The masked path either delegates to the plain reducer for a null mask or converts the logical mask to `GFC_LOGICAL_1`, optionally checks source/mask shape equality, and then ignores false mask elements during the scan. The scalar-mask path handles the false-mask case by creating or validating the destination shape and filling every location with zero.

## Dependencies
The file includes `libgfortran.h` and `assert.h` and is built only when `HAVE_GFC_REAL_16` and `HAVE_GFC_INTEGER_4` are available. It depends on `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and `compile_options.bounds_check`. `GFC_REAL_16_QUIET_NAN` branches specialize the scan in NaN-containing slices.

## Integration points
The runtime exports `maxloc1_4_r16`, `mmaxloc1_4_r16`, and `smaxloc1_4_r16`. The Fortran frontend can lower `MAXLOC` over quad-precision or equivalent `REAL(16)` arrays directly to these symbols.

## Risks
Platform support for `REAL(16)` varies, so this specialization may be less exercised than the narrower real variants. The explicit result allocation logic is duplicated across the three entry points. NaN and tie-handling behavior depend on subtle generated branches that should remain consistent with the broader `MAXLOC` family.

## Test/build signals
The primary build signal is successful compilation under the `REAL(16)` guard. There is no local executable test path. High-value regressions include NaNs, ties under both `BACK` modes, empty reductions, masked slices with no true elements, and caller-supplied result descriptors.
