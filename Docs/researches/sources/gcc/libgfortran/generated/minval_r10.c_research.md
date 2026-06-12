# Research: sources/gcc/libgfortran/generated/minval_r10.c

## Purpose
Implements dimension-reducing `MINVAL` for `REAL(KIND=10)` arrays. The runtime exports are `minval_r10`, `mminval_r10`, and `sminval_r10`.

## Important APIs/data structures
The file uses `gfc_array_r10` descriptors for source and result arrays and `gfc_array_l1` for masks. It relies on libgfortran descriptor helpers, `GFC_DIMENSION_SET`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`. Type-specific default macros are `GFC_REAL_10_HUGE`, optional `GFC_REAL_10_INFINITY`, and optional `GFC_REAL_10_QUIET_NAN`.

## Control flow
`minval_r10` validates the requested dimension, computes the reduced-rank output shape, allocates or validates the result, and then reduces one source slice per output element. Empty reduced extents produce `GFC_REAL_10_HUGE`. Otherwise the scan initializes from `INFINITY` or `HUGE`, optionally searches for a comparable seed under `QUIET_NAN` builds, and then updates the running minimum. `mminval_r10` adds parallel mask traversal and returns `HUGE` when the mask selects no values, or `QUIET_NAN` in builds that treat selected but non-comparable values that way. `sminval_r10` either delegates or fills the output with `GFC_REAL_10_HUGE`.

## Dependencies
Includes `libgfortran.h` and is built only under `HAVE_GFC_REAL_10 && HAVE_GFC_REAL_10`.

## Integration points
These helpers are part of the generated libgfortran runtime behind lowered `MINVAL` calls for 80-bit or extended-precision real arrays, integrating with descriptor allocation and runtime bounds checks.

## Risks
The generated `HAVE_BACK_ARG` branch appears invalid because it refers to an undeclared `back` parameter. Quiet-NaN and infinity support make edge-case results target-dependent. Real comparisons on extended precision are correct only if descriptor stride math remains coherent for sectioned arrays.

## Test/build signals
The file includes runtime dimension errors, optional result/mask extent checks, and explicit false scalar-mask filling. Important tests are NaN-heavy slices, all-false masks, empty reduced extents, and reductions over non-contiguous real sections.
