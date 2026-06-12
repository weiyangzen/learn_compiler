# Research: sources/gcc/libgfortran/generated/minval_r4.c

## Purpose
Implements dimension-reducing `MINVAL` for `REAL(KIND=4)` arrays. The runtime entry points are `minval_r4`, `mminval_r4`, and `sminval_r4`.

## Important APIs/data structures
Uses `gfc_array_r4` source/result descriptors and `gfc_array_l1` masks. Shape and traversal are driven by libgfortran descriptor macros plus `GFC_DIMENSION_SET`; allocation uses `xmallocarray`; optional bounds validation uses `bounds_ifunction_return` and `bounds_equal_extents`; and mask normalization uses `GFOR_POINTER_TO_L1`. Type sentinels are `GFC_REAL_4_HUGE`, optional `GFC_REAL_4_INFINITY`, and optional `GFC_REAL_4_QUIET_NAN`.

## Control flow
`minval_r4` validates `pdim`, computes the output descriptor with one fewer dimension, allocates or validates `retarray`, and reduces one slice per output element. Empty reduced extents write `GFC_REAL_4_HUGE`; otherwise the code scans for the minimum, optionally first finding a comparable seed when `QUIET_NAN` support is enabled. `mminval_r4` adds array-mask traversal and returns `HUGE` when the mask selects nothing. `sminval_r4` either delegates or fills the output array with `GFC_REAL_4_HUGE`.

## Dependencies
Depends on `libgfortran.h` and is compiled under `HAVE_GFC_REAL_4 && HAVE_GFC_REAL_4`.

## Integration points
These exported symbols implement lowered Fortran `MINVAL` calls for single-precision real arrays and integrate with the common libgfortran descriptor allocation and bounds-check framework.

## Risks
The dormant `HAVE_BACK_ARG` branch appears invalid because `back` is not declared. Optional quiet-NaN and infinity macros affect edge-case results across targets. Correctness on slices and transposes depends on the descriptor stride rewrite remaining consistent after dimension elimination.

## Test/build signals
The file includes dimension validation, optional result/mask extent checks, and explicit false scalar-mask filling. Valuable tests are NaN cases, empty reduced extents, all-false masks, and reductions over interior dimensions of sectioned arrays.
