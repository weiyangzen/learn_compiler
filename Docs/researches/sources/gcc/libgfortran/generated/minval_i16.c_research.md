# Research: sources/gcc/libgfortran/generated/minval_i16.c

## Purpose
Implements dimension-reducing `MINVAL` for `INTEGER(KIND=16)` arrays. The file exports `minval_i16`, `mminval_i16`, and `sminval_i16`.

## Important APIs/data structures
Uses `gfc_array_i16` descriptors for input and output and `gfc_array_l1` for masks. Runtime integration relies on descriptor macros, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, and mask normalization through `GFOR_POINTER_TO_L1`. Type-specific sentinels are `GFC_INTEGER_16_HUGE`, optional `GFC_INTEGER_16_INFINITY`, and optional `GFC_INTEGER_16_QUIET_NAN`.

## Control flow
`minval_i16` converts the requested dimension to zero-based form, computes the reduced-rank traversal metadata, allocates or validates the return descriptor, and reduces one slice per output cell. Empty reduced extents write `GFC_INTEGER_16_HUGE`; otherwise the code scans the slice and updates the running minimum. If `GFC_INTEGER_16_QUIET_NAN` is enabled, the implementation first tries to find a comparable seed and returns `QUIET_NAN` when every candidate is non-comparable. `mminval_i16` performs the same reduction with a parallel logical mask walk and returns `HUGE` when the mask selects nothing. `sminval_i16` either delegates or fills the output array with `GFC_INTEGER_16_HUGE`.

## Dependencies
Depends on `libgfortran.h` and is guarded by `HAVE_GFC_INTEGER_16 && HAVE_GFC_INTEGER_16`.

## Integration points
The exported symbols are part of libgfortran’s generated reduction runtime for 16-byte integers, using the same descriptor allocation and bounds-check conventions as the other numeric `MINVAL` implementations.

## Risks
As in the other numeric `MINVAL` generators, a dormant `HAVE_BACK_ARG` branch references an undeclared `back` parameter and appears unsafe if ever enabled. Result semantics vary with compile-time `INFINITY` and `QUIET_NAN` macros. The code assumes descriptor extents and strides are coherent after dimension elision.

## Test/build signals
The file contains runtime dimension validation, optional shape checks, and mask extent validation when bounds checking is active. Regression targets should include large-kind integer descriptors, all-false masks, empty slices, and non-contiguous sections.
