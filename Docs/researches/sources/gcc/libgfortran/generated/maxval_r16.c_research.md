# Research: sources/gcc/libgfortran/generated/maxval_r16.c

## Purpose
Implements dimension-reducing `MAXVAL` for `REAL(16)` arrays.

## Important APIs/data structures
- Exported entry points: `maxval_r16`, `mmaxval_r16`, `smaxval_r16`.
- Source/result descriptors are `gfc_array_r16`; masks use `gfc_array_l1`.
- Initializes per-slice results with `-GFC_REAL_16_INFINITY` when available, otherwise `-GFC_REAL_16_HUGE`.
- Includes optional quiet-NaN handling paths from the shared generator template.

## Control flow
- `maxval_r16` validates the reduction dimension, allocates or checks the reduced-rank result descriptor, and computes maxima slice by slice.
- `mmaxval_r16` performs masked reductions with special handling to distinguish all-false masks from masked NaN-only selections when the quiet-NaN macro is active.
- `smaxval_r16` handles scalar masks by delegating on true and by allocating/validating then filling the output array with `-GFC_REAL_16_HUGE` on false.

## Dependencies
- `libgfortran.h` for descriptor management, allocation, bounds checks, runtime errors, and logical-mask normalization.
- Build guard: `#if defined(HAVE_GFC_REAL_16) && defined(HAVE_GFC_REAL_16)`.

## Integration points
- Used by libgfortran to implement `MAXVAL` on quad-precision real arrays with explicit `DIM`.
- Shares the common generated reduction ABI with the rest of this file family.

## Risks
- NaN and infinity semantics depend on target feature macros.
- False scalar masks and empty masked selections resolve to `-HUGE`, which is correct for the intrinsic but easy to misread as data.
- Large element width magnifies allocation and stride mistakes in descriptor-driven traversal.

## Test/build signals
- No file-local tests are included.
- This specialization only builds when `REAL(16)` support is enabled for the target runtime.
- Important test signals include NaN propagation cases, all-false masks, rank/extent validation, and noncontiguous slices.
