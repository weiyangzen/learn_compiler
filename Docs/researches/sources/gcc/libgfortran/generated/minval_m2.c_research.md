# Research: sources/gcc/libgfortran/generated/minval_m2.c

## Purpose
Implements dimension-reducing `MINVAL` for the generated `m2` specialization with `gfc_array_m2` descriptors. It exports `minval_m2`, `mminval_m2`, and `sminval_m2`.

## Important APIs/data structures
The implementation uses `gfc_array_m2` source/result descriptors, `gfc_array_l1` masks, descriptor rank/extent/stride helpers, `GFC_DIMENSION_SET` for result shape setup, `xmallocarray` for allocation, and optional bounds helpers. Default values come from `GFC_UINTEGER_2_HUGE`, optional `GFC_UINTEGER_2_INFINITY`, and optional `GFC_UINTEGER_2_QUIET_NAN`.

## Control flow
`minval_m2` validates `pdim`, computes the reduced-rank output shape, allocates or checks `retarray`, and then reduces the chosen dimension for every output position. Empty reduced extents yield `GFC_UINTEGER_2_HUGE`; otherwise the code scans the slice and updates the running minimum. If quiet-NaN support is compiled in, a comparable-seed prepass can cause the routine to return `GFC_UINTEGER_2_QUIET_NAN`. `mminval_m2` adds logical-mask traversal and returns `HUGE` when no masked element is selected. `sminval_m2` either delegates or fills the output array with `GFC_UINTEGER_2_HUGE`.

## Dependencies
Depends on `libgfortran.h` and is built under `HAVE_GFC_UINTEGER_2 && HAVE_GFC_UINTEGER_2`.

## Integration points
These entry points are part of libgfortran’s generated reduction layer and are used for lowered `MINVAL` operations on the `m2` array kind.

## Risks
The inherited `HAVE_BACK_ARG` branch is not credible because it mentions an undeclared `back`. Build-time sentinel macro availability changes corner-case behavior. Sectioned arrays rely on exact descriptor stride bookkeeping after the reduced dimension is removed.

## Test/build signals
The file exposes runtime dimension errors, optional bounds and mask extent checks, and explicit false scalar-mask filling. Useful tests are masked/no-selected-element cases, empty reduced extents, and reductions over transposed or strided arrays.
