# Research: sources/gcc/libgfortran/generated/minloc1_16_r17.c

## Purpose
This file implements the `REAL(17)` variant of `MINLOC` reduced along a selected dimension, returning `INTEGER(16)` positions. It exports `minloc1_16_r17`, `mminloc1_16_r17`, and `sminloc1_16_r17`.

## Important APIs/data structures
- `gfc_array_r17` and `const GFC_REAL_17 *` provide access to the source descriptor and payload.
- Results are written through `gfc_array_i16`.
- Reduced-shape traversal uses `count`, `extent`, `sstride`, `dstride`, and `mstride`.
- Minimum initialization is based on `GFC_REAL_17_INFINITY` or `GFC_REAL_17_HUGE`, with optional `GFC_REAL_17_QUIET_NAN` startup handling.

## Control flow
- `minloc1_16_r17` validates the 1-based `DIM`, computes the reduction-axis stride and length, and collapses that dimension out of the output rank.
- It lazily allocates the reduced result array and scans each slice along the reduction axis, recording the winning 1-based index.
- The floating-point scan supports a first-valid-value bootstrap when NaN macros are defined, then uses strict or non-strict comparisons according to `back`.
- `mminloc1_16_r17` performs the same logic under an elementwise logical array mask and yields zero when a slice has no selected elements.
- `sminloc1_16_r17` implements the scalar logical mask wrapper that either delegates or returns all zeros.

## Dependencies
- `libgfortran.h` for descriptor, allocation, mask, and runtime helper APIs.
- `<assert.h>` included by the template.

## Integration points
- Exists for targets exposing `REAL(17)` support in libgfortran.
- Maintains interface parity with the other floating-point `minloc1_16_*` instantiations.
- Uses the standard libgfortran descriptor ABI, enabling array-section and temporary support.

## Risks
- `REAL(17)` is niche and may receive limited platform coverage, increasing regression risk.
- NaN bootstrap logic is macro-controlled and therefore sensitive to target configuration differences.
- Generator-wide changes to the floating-point template would affect this file even if it is rarely built locally.

## Test/build signals
- Build guard: `HAVE_GFC_REAL_17 && HAVE_GFC_INTEGER_16`.
- Recommended tests: NaN-heavy slices, equal minima with `back` toggled, masked slices with no true elements, and scalar false mask behavior.
- Invalid `DIM` and bad mask kind paths provide straightforward failure signals.
