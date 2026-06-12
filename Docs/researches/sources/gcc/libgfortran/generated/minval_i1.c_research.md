# Research: sources/gcc/libgfortran/generated/minval_i1.c

## Purpose
Implements dimension-reducing `MINVAL` for `INTEGER(KIND=1)` arrays. It exports `minval_i1`, `mminval_i1`, and `sminval_i1` for plain, array-mask, and scalar-mask reductions respectively.

## Important APIs/data structures
The file works with `gfc_array_i1` source/result descriptors and `gfc_array_l1` masks. Core runtime helpers are `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`. Sentinel macros include `GFC_INTEGER_1_HUGE`, optional `GFC_INTEGER_1_INFINITY`, and optional `GFC_INTEGER_1_QUIET_NAN`.

## Control flow
`minval_i1` validates `pdim`, derives the reduced-rank output shape, allocates or checks `retarray`, and then iterates every output position. For each slice along the reduced dimension it initializes `result` from `INFINITY` or `HUGE`, returns `HUGE` for empty reduced extents, and otherwise scans the slice to compute the minimum. When `GFC_INTEGER_1_QUIET_NAN` is defined, the code first looks for a comparable seed and produces `QUIET_NAN` if no comparable element is found. `mminval_i1` adds logical-mask normalization and parallel mask traversal; if the mask selects nothing, the result becomes `HUGE`, or `QUIET_NAN` if the build defines that behavior and the selected values are all non-comparable. `sminval_i1` either delegates or fills the result array with `GFC_INTEGER_1_HUGE`.

## Dependencies
Includes only `libgfortran.h` and is compiled under `HAVE_GFC_INTEGER_1 && HAVE_GFC_INTEGER_1`.

## Integration points
These exported routines are the runtime implementation for lowered `MINVAL(..., dim=...)` calls on kind-1 integers. They integrate directly with libgfortran descriptor allocation, bounds checking, and logical-mask canonicalization.

## Risks
There is a dormant `#ifdef HAVE_BACK_ARG` path that calls `minval_i1(..., back)` even though `back` is not declared in this file; if that macro were enabled for this specialization, the build would break. The optional `QUIET_NAN` path also makes result semantics build-configuration dependent. Descriptor stride correctness is critical for non-contiguous slices.

## Test/build signals
The file has explicit dimension errors, allocation logic, optional bounds checks, and explicit all-false scalar-mask filling. Strong tests are empty reduced extents, masked slices with no true entries, NaN-like comparable-edge cases under relevant macros, and reductions over non-leading dimensions.
