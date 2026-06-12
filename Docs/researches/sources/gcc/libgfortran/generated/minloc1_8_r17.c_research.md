# Research: sources/gcc/libgfortran/generated/minloc1_8_r17.c

## Purpose
This generated file implements the `MINLOC` runtime specialization for `REAL(17)` source arrays with `INTEGER(8)` location results. It is structurally identical to the other numeric `minloc1_8_*` files but tailored to the `GFC_REAL_17` type and its comparison macros.

## Important APIs/data structures
- Exported functions:
  - `minloc1_8_r17`
  - `mminloc1_8_r17`
  - `sminloc1_8_r17`
- Main types:
  - `gfc_array_r17`, `gfc_array_i8`, `gfc_array_l1`
  - `index_type` for dimension arithmetic and cursor state
- Shared helpers:
  - descriptor access macros for rank/extents/strides
  - `GFC_DIMENSION_SET`, `xmallocarray`
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1`

## Control flow
- `minloc1_8_r17` validates `DIM`, computes traversal metadata, shapes the result descriptor, and iterates over every slice that remains after the selected dimension is removed.
- For each slice, it scans the reduced `REAL(17)` line, choosing the minimum element’s 1-based location and storing it into the `INTEGER(8)` result array.
- `back` determines whether equal minima prefer the first or last occurrence.
- The generated floating-point template seeds comparisons with `GFC_REAL_17_INFINITY` or `GFC_REAL_17_HUGE` and optionally includes `GFC_REAL_17_QUIET_NAN` handling.
- `mminloc1_8_r17` adds array-mask traversal and zero-result behavior for slices with no selected element.
- `sminloc1_8_r17` delegates to the unmasked function for true masks and otherwise emits a same-shaped zero-filled result.

## Dependencies
- Conditional compilation via `HAVE_GFC_REAL_17` and `HAVE_GFC_INTEGER_8`.
- libgfortran descriptor/runtime APIs.
- Optional logical-16 and quiet-NaN/sentinel macros.

## Integration points
- Front-end lowering uses these entry points for `MINLOC` over `REAL(17)` arrays when such a kind exists on the target.
- The source is generator-maintained and aligned with the rest of the `minloc1_8_*` matrix.
- Integrates with global runtime bounds checking and allocation policy.

## Risks
- `REAL(17)` is an unusual target-specific kind, so availability and coverage are likely sparse.
- Floating comparison behavior, especially around NaNs, is macro- and platform-sensitive.
- Descriptor mistakes propagate into traversal errors or runtime diagnostics.
- As with other variants, all-false masks intentionally produce zero locations.

## Test/build signals
- Useful indicators:
  - target builds that define `HAVE_GFC_REAL_17`,
  - runtime `MINLOC` tests over `REAL(17)` data,
  - tie and NaN cases with `BACK`,
  - array-mask and scalar-mask paths,
  - bounds-check coverage.
