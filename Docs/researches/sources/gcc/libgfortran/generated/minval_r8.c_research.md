# Research: sources/gcc/libgfortran/generated/minval_r8.c

## Purpose
Implements dimension-reducing `MINVAL` for `REAL(KIND=8)` arrays. It exports `minval_r8`, `mminval_r8`, and `sminval_r8`.

## Important APIs/data structures
The implementation uses `gfc_array_r8` descriptors for source and result arrays and `gfc_array_l1` for masks. It depends on libgfortran descriptor rank/extent/stride helpers, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`. Type-specific default macros are `GFC_REAL_8_HUGE`, optional `GFC_REAL_8_INFINITY`, and optional `GFC_REAL_8_QUIET_NAN`.

## Control flow
`minval_r8` validates the requested dimension, constructs the reduced-rank result shape, allocates or checks the output descriptor, and then scans one slice along the reduced dimension for each output element. Empty reduced extents yield `GFC_REAL_8_HUGE`; otherwise the scan computes the minimum, with an optional comparable-seed prepass under quiet-NaN builds. `mminval_r8` performs the same reduction with a parallel mask walk and returns `HUGE` when no element is selected. `sminval_r8` either delegates or fills every output element with `GFC_REAL_8_HUGE`.

## Dependencies
Includes `libgfortran.h` and is built only when `HAVE_GFC_REAL_8 && HAVE_GFC_REAL_8`.

## Integration points
These runtime helpers back lowered `MINVAL` operations for double-precision real arrays and integrate with the same descriptor allocation and bounds-check paths as the other generated reducers.

## Risks
The inherited `HAVE_BACK_ARG` path references an undeclared `back` parameter and looks unusable. Edge-case behavior changes with compile-time infinity and quiet-NaN support. The rank-reduction traversal is descriptor-sensitive for non-contiguous or reordered arrays.

## Test/build signals
The file provides runtime dimension checking, dynamic allocation, optional shape validation, and explicit false scalar-mask behavior. Good tests include NaN handling, all-false masks, zero-length reductions, and strided or transposed inputs.
