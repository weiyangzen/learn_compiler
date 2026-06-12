# Research: sources/gcc/libgfortran/generated/minloc1_16_m1.c

## Purpose
This file implements the `MINLOC` reduction-along-dimension helper for `UNSIGNED INTEGER(1)`-style `gfc_array_m1` arrays, returning `INTEGER(16)` indices. It exports `minloc1_16_m1`, `mminloc1_16_m1`, and `sminloc1_16_m1`.

## Important APIs/data structures
- Source data uses `gfc_array_m1` and `const GFC_UINTEGER_1 *`.
- Results use `gfc_array_i16`; logical masks use `gfc_array_l1`.
- Minimum initialization uses `GFC_UINTEGER_1_INFINITY` or `GFC_UINTEGER_1_HUGE`.
- Descriptor helpers and mask byte-stride helpers mirror the signed integer reducers.

## Control flow
- `minloc1_16_m1` validates `DIM`, computes reduction length/stride, and derives the output shape by removing the reduced dimension.
- It allocates the result descriptor if absent and returns immediately on empty output extents.
- Each slice is scanned along the reduced axis; the smallest unsigned value wins, with `back` controlling whether equal minima prefer the last or first occurrence.
- `mminloc1_16_m1` performs a masked version of the same scan, first locating a masked-in element to seed `minval`, then continuing only across true mask positions.
- `sminloc1_16_m1` handles scalar logical masks by delegating on true/missing masks or writing zeros across the reduced result when false.

## Dependencies
- `libgfortran.h` for descriptors, runtime errors, allocation, and logical-mask normalization.
- `<assert.h>` included by the generated template.

## Integration points
- Serves libgfortran callers operating on unsigned 1-byte integer arrays exposed through the `m1` descriptor family.
- Shares the generic `minloc1_16_*` control structure with signed and floating-point siblings.
- Requires target support for both `HAVE_GFC_UINTEGER_1` and `HAVE_GFC_INTEGER_16`.

## Risks
- Unsigned comparisons change ordering behavior relative to signed integer variants; a wrong descriptor type at the call site would silently change semantics.
- The file inherits template branches for NaN-like macros even though unsigned integer NaN concepts are not typical, so platform macro definitions deserve attention.
- Result-shape validation is partial unless bounds checking is enabled.

## Test/build signals
- Build guard coverage is explicit in the preprocessor condition.
- Useful tests include unsigned wrap-near values, masked-out slices, scalar false mask behavior, and non-contiguous section traversal.
- Consistency checks against sibling unsigned instantiations (`m2`, `m4`, `m8`, `m16`) would mainly target generator correctness.
