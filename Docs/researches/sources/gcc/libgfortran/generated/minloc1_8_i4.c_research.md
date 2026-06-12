# Research: sources/gcc/libgfortran/generated/minloc1_8_i4.c

## Purpose
This file implements the generated libgfortran `MINLOC` kernel for `INTEGER(4)` input arrays with `INTEGER(8)` location results. It supports direct reductions, reductions constrained by an array mask, and reductions controlled by a scalar mask.

## Important APIs/data structures
- Exported runtime interfaces:
  - `minloc1_8_i4`
  - `mminloc1_8_i4`
  - `sminloc1_8_i4`
- Descriptor and runtime types:
  - `gfc_array_i4`, `gfc_array_i8`, `gfc_array_l1`
  - `index_type` for ranks, extents, and cursor arithmetic
- Shared helper APIs:
  - `GFC_DESCRIPTOR_*` accessors
  - `GFC_DIMENSION_SET`
  - `xmallocarray`
  - `runtime_error`
  - `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1`

## Control flow
- The unmasked path derives a zero-based reduction dimension from `pdim`, validates it, and computes the per-slice traversal metadata for all non-reduced dimensions.
- It initializes or validates the destination descriptor, then performs a nested iteration:
  - outer loop over slices that remain after removing `DIM`,
  - inner scan over the reduced `INTEGER(4)` elements.
- The chosen result for each slice is the 1-based position of the minimum element, with `back` choosing whether ties prefer the first or last occurrence.
- The numeric template uses `GFC_INTEGER_4_INFINITY` or `GFC_INTEGER_4_HUGE` as the initial comparison sentinel and has optional `QUIET_NAN` handling.
- `mminloc1_8_i4` mirrors the same traversal but adds mask normalization and mask extent checks. It only considers elements whose corresponding logical mask value is true.
- `sminloc1_8_i4` is an adapter around scalar masks: it delegates when the mask is true or absent, and otherwise produces a correctly shaped array of zeros.

## Dependencies
- Conditional build macros: `HAVE_GFC_INTEGER_4` and `HAVE_GFC_INTEGER_8`.
- Shared libgfortran runtime descriptor ABI.
- Optional macros for logical-16 support and numeric sentinel/quiet-NaN behavior.

## Integration points
- Reached from front-end lowering of `MINLOC` on `INTEGER(4)` arrays when the returned location kind is 8.
- Uses the same generator skeleton as the other non-character `minloc1_8_*` implementations, making it part of a mechanically maintained family.
- Participates in libgfortran’s descriptor allocation and runtime bounds-check subsystem.

## Risks
- Non-contiguous arrays rely on stride correctness; any descriptor mismatch propagates directly into wrong traversal.
- The all-zero fill behavior for false scalar masks can hide shape mistakes unless bounds checks are active.
- Mask-kind normalization is strict and fails hard on unsupported logical storage formats.
- Generated duplication increases the chance of broad regressions if the generator changes.

## Test/build signals
- Good indicators include:
  - `MINLOC` over `INTEGER(4)` arrays with various `DIM` values,
  - tie cases that distinguish `BACK` semantics,
  - masked reductions with partial and empty selections,
  - bounds-check configurations that validate result shape and mask congruence.
