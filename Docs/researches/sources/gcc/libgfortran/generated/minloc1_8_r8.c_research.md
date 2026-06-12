# Research: sources/gcc/libgfortran/generated/minloc1_8_r8.c

## Purpose
This generated file implements `MINLOC` for `REAL(8)` source arrays with `INTEGER(8)` location results. It is the double-precision member of the rank-reducing `minloc1_8_*` runtime family and supports unmasked, array-masked, and scalar-masked reductions.

## Important APIs/data structures
- Exported entry points:
  - `minloc1_8_r8`
  - `mminloc1_8_r8`
  - `sminloc1_8_r8`
- Runtime descriptor types:
  - `gfc_array_r8`, `gfc_array_i8`, `gfc_array_l1`
- Shared helpers:
  - descriptor rank/extents/stride accessors
  - `GFC_DIMENSION_SET`, `xmallocarray`
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1`

## Control flow
- `minloc1_8_r8` validates the Fortran `DIM` argument, computes the reduced-axis traversal parameters, and allocates or validates the result descriptor.
- It iterates over each slice in the retained dimensions and scans the reduced `REAL(8)` values to produce a 1-based minimum location.
- `back` switches tie handling between first and last minimum occurrence.
- Comparison initialization comes from `GFC_REAL_8_INFINITY` or `GFC_REAL_8_HUGE`, and optional `GFC_REAL_8_QUIET_NAN` logic handles NaN-sensitive candidate selection.
- `mminloc1_8_r8` adds array-mask normalization and lockstep mask traversal. Slices with no true mask entry return `0`.
- `sminloc1_8_r8` either delegates to the unmasked function or zero-fills the output for false scalar masks.

## Dependencies
- Build macros: `HAVE_GFC_REAL_8` and `HAVE_GFC_INTEGER_8`.
- Shared libgfortran descriptor/runtime interfaces.
- Optional logical-16 and quiet-NaN target support.

## Integration points
- Used by the compiler’s lowered `MINLOC` calls for double-precision real arrays.
- Mirrors the common numeric generator pattern shared across integer, unsigned, and other real specializations.
- Relies on shared bounds-check facilities for result and mask validation.

## Risks
- Floating-point corner cases depend on target NaN and comparison macros.
- Descriptor-driven traversal is easy to get wrong upstream and hard to detect without good tests on strided sections.
- False scalar masks allocate and fill zero results instead of bypassing descriptor logic entirely.
- Runtime errors are used for dimension and mask-kind failures.

## Test/build signals
- Useful validation:
  - `MINLOC` on `REAL(8)` arrays with varying rank and `DIM`,
  - `BACK` tie behavior,
  - NaN-heavy cases where supported,
  - array-mask and scalar-mask scenarios,
  - bounds-check builds.
