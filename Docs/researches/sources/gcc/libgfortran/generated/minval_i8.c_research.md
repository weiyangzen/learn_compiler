# Research: sources/gcc/libgfortran/generated/minval_i8.c

## Purpose
Implements dimension-reducing `MINVAL` for `INTEGER(KIND=8)` arrays. The file exports `minval_i8`, `mminval_i8`, and `sminval_i8`.

## Important APIs/data structures
Uses `gfc_array_i8` descriptors for data, `gfc_array_l1` for masks, `index_type` loop metadata, and libgfortran descriptor helpers for shape and stride handling. Allocation uses `xmallocarray`, bounds checking uses `bounds_ifunction_return` and `bounds_equal_extents`, and mask canonicalization uses `GFOR_POINTER_TO_L1`. Type sentinels are `GFC_INTEGER_8_HUGE`, optional `GFC_INTEGER_8_INFINITY`, and optional `GFC_INTEGER_8_QUIET_NAN`.

## Control flow
`minval_i8` validates the dimension, derives the reduced-rank result descriptor, allocates or checks the output, and reduces one source slice per result element. If the reduced extent is empty it writes `GFC_INTEGER_8_HUGE`; otherwise it scans for the minimum, with an optional comparable-seed prepass under `QUIET_NAN` builds. `mminval_i8` adds mask traversal and returns `HUGE` when the mask selects no elements. `sminval_i8` either delegates to `minval_i8` or fills the whole output with `GFC_INTEGER_8_HUGE`.

## Dependencies
Includes `libgfortran.h` only and is compiled under `HAVE_GFC_INTEGER_8 && HAVE_GFC_INTEGER_8`.

## Integration points
These exported helpers support lowered `MINVAL` reductions for 64-bit integer arrays and plug directly into the normal libgfortran descriptor allocation and bounds-check framework.

## Risks
The generated `HAVE_BACK_ARG` branch appears invalid because it references an undeclared `back` argument. Quiet-NaN and infinity support make reduction semantics target-dependent at compile time. The reduced-rank traversal code is sensitive to descriptor integrity on transposed or sliced arrays.

## Test/build signals
The code contains dimension validation, optional bounds checks, and explicit false-scalar-mask filling. Good regression coverage includes empty reduced extents, all-false masks, interior-dimension reductions, and non-unit strides.
