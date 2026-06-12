# Research: sources/gcc/libgfortran/generated/minloc1_16_m2.c

## Purpose
This file implements `MINLOC` reduced along a selected dimension for `UNSIGNED INTEGER(2)` arrays, returning `INTEGER(16)` location indices. It exports `minloc1_16_m2`, `mminloc1_16_m2`, and `sminloc1_16_m2`.

## Important APIs/data structures
- Source data is described by `gfc_array_m2` and accessed as `const GFC_UINTEGER_2 *`.
- Result storage uses `gfc_array_i16`; optional masks use `gfc_array_l1`.
- Per-dimension arrays encode reduced output extents plus data and mask strides.
- Minimum seeding uses `GFC_UINTEGER_2_INFINITY` or `GFC_UINTEGER_2_HUGE`.

## Control flow
- `minloc1_16_m2` converts the incoming 1-based dimension to zero-based indexing, validates it, and builds reduced-rank traversal metadata.
- It allocates the result descriptor if necessary, then iterates slice-by-slice across all dimensions except the reduction axis.
- For each slice, it finds the minimum unsigned 2-byte value and stores its 1-based position, with `back` selecting last or first equal minimum.
- `mminloc1_16_m2` traverses source and mask together, returning zero for slices with no true mask elements.
- `sminloc1_16_m2` skips data traversal entirely when the scalar mask is false and instead emits a correctly shaped zero result.

## Dependencies
- `libgfortran.h` for descriptor primitives, allocation, logical mask conversion, and runtime diagnostics.
- `<assert.h>` as part of the generated template.

## Integration points
- Participates in the unsigned-integer `MINLOC` runtime family for front-end generated Fortran code.
- Accepts preallocated result descriptors or allocates them lazily, following libgfortran descriptor conventions.
- Shares all slice-traversal logic with sibling `m1`, `m4`, `m8`, and `m16` instantiations.

## Risks
- Unsigned ordering is file-specific; using the wrong descriptor family at the call site changes semantics without a compile-time error here.
- The shape-collapsing logic must remain consistent with the surrounding template family or multi-rank results will be wrong.
- Mask stride bugs would be especially hard to notice when masks are contiguous but data is strided.

## Test/build signals
- Build requires `HAVE_GFC_UINTEGER_2` and `HAVE_GFC_INTEGER_16`.
- Strong tests include masked slices with only one true element, repeated minima under both `back` modes, and array-section inputs with non-unit strides.
- Negative tests can exercise invalid `DIM`, mismatched mask extents, and invalid logical kinds.
