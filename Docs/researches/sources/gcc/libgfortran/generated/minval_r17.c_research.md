# Research: sources/gcc/libgfortran/generated/minval_r17.c

## Purpose
Implements dimension-reducing `MINVAL` for `REAL(KIND=17)` arrays. The file exports `minval_r17`, `mminval_r17`, and `sminval_r17`.

## Important APIs/data structures
The implementation uses `gfc_array_r17` descriptors for data, `gfc_array_l1` for masks, and the standard libgfortran descriptor helpers for shape and stride management. Allocation uses `xmallocarray`; optional shape validation uses `bounds_ifunction_return` and `bounds_equal_extents`; mask storage is normalized through `GFOR_POINTER_TO_L1`. Type defaults are `GFC_REAL_17_HUGE`, optional `GFC_REAL_17_INFINITY`, and optional `GFC_REAL_17_QUIET_NAN`.

## Control flow
`minval_r17` validates the reduction dimension, computes the reduced-rank output descriptor, allocates or checks the destination, and scans one source slice per output element. Empty reduced extents produce `GFC_REAL_17_HUGE`; otherwise the code computes the minimum value, with an optional comparable-seed prepass under `QUIET_NAN` support. `mminval_r17` repeats the reduction with an array mask and returns `HUGE` when no element is selected. `sminval_r17` either delegates to the unmasked reducer or fills the result with `GFC_REAL_17_HUGE`.

## Dependencies
Includes `libgfortran.h` and is guarded by `HAVE_GFC_REAL_17 && HAVE_GFC_REAL_17`.

## Integration points
These symbols sit in the generated libgfortran runtime path for `MINVAL` on the `r17` real specialization, using the shared descriptor allocation and mask checking mechanisms.

## Risks
The inherited `HAVE_BACK_ARG` branch is still suspect because it references an undeclared `back`. Quiet-NaN and infinity support are compile-time semantic switches. Because `r17` is target-specific, portability and descriptor assumptions deserve extra scrutiny.

## Test/build signals
The implementation exposes runtime dimension errors, optional bounds and mask extent checks, and explicit false scalar-mask filling. Good tests are NaN-heavy slices, empty reduced dimensions, all-false masks, and non-unit-stride sections.
