# Research: sources/gcc/libgfortran/generated/minval_r16.c

## Purpose
Implements dimension-reducing `MINVAL` for `REAL(KIND=16)` arrays. It exports `minval_r16`, `mminval_r16`, and `sminval_r16`.

## Important APIs/data structures
Uses `gfc_array_r16` descriptors for input and output and `gfc_array_l1` for masks. The reducer depends on descriptor rank/extent/stride helpers, `GFC_DIMENSION_SET`, `xmallocarray`, bounds helpers, and logical-mask canonicalization via `GFOR_POINTER_TO_L1`. Type sentinels are `GFC_REAL_16_HUGE`, optional `GFC_REAL_16_INFINITY`, and optional `GFC_REAL_16_QUIET_NAN`.

## Control flow
`minval_r16` validates `pdim`, derives the reduced-rank shape, allocates or checks the output descriptor, and reduces one slice per output element. Empty reduced extents write `GFC_REAL_16_HUGE`; otherwise the code scans the slice for the minimum and optionally performs a comparable-seed prepass under `QUIET_NAN` builds. `mminval_r16` performs the same scan while traversing an array mask, returning `HUGE` when the mask selects nothing and `QUIET_NAN` in the selected-but-non-comparable case when that macro is available. `sminval_r16` either delegates or fills the result array with `GFC_REAL_16_HUGE`.

## Dependencies
Depends on `libgfortran.h` and is compiled under `HAVE_GFC_REAL_16 && HAVE_GFC_REAL_16`.

## Integration points
These exported runtime entries implement lowered `MINVAL` for quad-precision real arrays and share the normal libgfortran allocation and bounds-check integration points.

## Risks
The dormant `HAVE_BACK_ARG` path appears broken because no `back` argument exists in this specialization. The result contract varies with compile-time infinity and quiet-NaN support. Large real kinds increase sensitivity to descriptor layout and target portability.

## Test/build signals
The code includes dimension validation, dynamic allocation, optional bounds checks, and explicit handling for false scalar masks. Useful tests are NaN propagation cases, empty slices, all-false masks, and non-contiguous quad-precision array sections.
