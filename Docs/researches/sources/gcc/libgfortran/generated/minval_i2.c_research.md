# Research: sources/gcc/libgfortran/generated/minval_i2.c

## Purpose
Implements dimension-reducing `MINVAL` for `INTEGER(KIND=2)` arrays. It provides the runtime entry points `minval_i2`, `mminval_i2`, and `sminval_i2`.

## Important APIs/data structures
The implementation uses `gfc_array_i2` descriptors for source and destination, `gfc_array_l1` for masks, and the standard descriptor helpers for rank, extent, stride, stride-bytes, and shape setup. Allocation is handled through `xmallocarray`, and optional bounds validation uses `bounds_ifunction_return` plus `bounds_equal_extents`. Sentinel macros are `GFC_INTEGER_2_HUGE`, optional `GFC_INTEGER_2_INFINITY`, and optional `GFC_INTEGER_2_QUIET_NAN`.

## Control flow
`minval_i2` validates the requested dimension, computes the output shape by removing that dimension, allocates or validates `retarray`, and then performs one reduction per output cell. Each slice starts from `INFINITY` or `HUGE`, writes `HUGE` if the reduced extent is empty, and otherwise scans for the minimum value. When the build provides `GFC_INTEGER_2_QUIET_NAN`, the scan first seeks a comparable seed and can return `QUIET_NAN` if none is found. `mminval_i2` threads a logical mask alongside the data and returns `HUGE` when the mask selects no element. `sminval_i2` either delegates to the unmasked reducer or fills the result with `GFC_INTEGER_2_HUGE`.

## Dependencies
Includes `libgfortran.h` and is compiled only under `HAVE_GFC_INTEGER_2 && HAVE_GFC_INTEGER_2`.

## Integration points
These symbols back lowered Fortran `MINVAL` reductions on kind-2 integers and integrate with libgfortran descriptor allocation and bounds-check policy.

## Risks
The generated file inherits the dormant `HAVE_BACK_ARG` branch that references an undeclared `back`, making that configuration suspect. Compile-time NaN/infinity support changes observable result behavior. Incorrect descriptor stride handling would surface on sectioned or transposed arrays.

## Test/build signals
The code checks invalid dimensions, can allocate the result descriptor, and optionally verifies result and mask extents. Good tests include non-leading reductions, all-false masks, empty reduced extents, and non-contiguous descriptor layouts.
