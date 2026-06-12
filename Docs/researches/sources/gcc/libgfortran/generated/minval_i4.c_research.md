# Research: sources/gcc/libgfortran/generated/minval_i4.c

## Purpose
Implements dimension-reducing `MINVAL` for `INTEGER(KIND=4)` arrays. The runtime exports are `minval_i4`, `mminval_i4`, and `sminval_i4`.

## Important APIs/data structures
Source and destination use `gfc_array_i4`; masks use `gfc_array_l1`. The code depends on libgfortran descriptor macros, `GFC_DIMENSION_SET`, `xmallocarray`, `GFOR_POINTER_TO_L1`, and optional bounds helpers. Type-specific default values come from `GFC_INTEGER_4_HUGE`, optional `GFC_INTEGER_4_INFINITY`, and optional `GFC_INTEGER_4_QUIET_NAN`.

## Control flow
`minval_i4` validates `pdim`, rewrites descriptor traversal to skip that dimension, allocates or verifies the result array, and then computes one minimum per output element. Empty reduced extents produce `GFC_INTEGER_4_HUGE`; otherwise the reduced-dimension scan updates a running minimum. If `QUIET_NAN` support is compiled in, the function first searches for a comparable seed and may return `GFC_INTEGER_4_QUIET_NAN` instead of a numeric minimum. `mminval_i4` runs the same reduction with an array mask and emits `HUGE` when nothing is selected. `sminval_i4` either calls the unmasked reducer or fills the output array with `GFC_INTEGER_4_HUGE`.

## Dependencies
This file includes `libgfortran.h` and is guarded by `HAVE_GFC_INTEGER_4 && HAVE_GFC_INTEGER_4`.

## Integration points
The exported routines are part of the generated libgfortran runtime used by Fortran `MINVAL` lowering for default-size integers. They share the standard descriptor allocation and bounds-check paths with the rest of the reduction family.

## Risks
A dormant `HAVE_BACK_ARG` configuration appears invalid because the generated code refers to `back` without declaring it. Result behavior depends on optional infinity and quiet-NaN macros. Non-contiguous array sections rely on correct stride and extent bookkeeping after dimension removal.

## Test/build signals
The implementation exposes runtime dimension checks, allocation through `xmallocarray`, and optional mask/result extent validation. Useful tests are masked and unmasked reductions over interior dimensions, zero-length slices, and strided array sections.
