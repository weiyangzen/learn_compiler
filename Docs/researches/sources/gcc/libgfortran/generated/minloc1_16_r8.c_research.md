# Research: sources/gcc/libgfortran/generated/minloc1_16_r8.c

## Purpose
This generated runtime file implements dimension-wise `MINLOC` for `REAL(8)` arrays, returning `INTEGER(16)` minimum positions. It exports `minloc1_16_r8`, `mminloc1_16_r8`, and `sminloc1_16_r8`.

## Important APIs/data structures
- Source descriptor type `gfc_array_r8` is read as `const GFC_REAL_8 *`.
- Result descriptor type is `gfc_array_i16`.
- Traversal and shape bookkeeping use descriptor-derived extent/stride arrays.
- Minimum initialization relies on `GFC_REAL_8_INFINITY` or `GFC_REAL_8_HUGE`, with optional `GFC_REAL_8_QUIET_NAN` startup handling.

## Control flow
- `minloc1_16_r8` validates the chosen reduction dimension, computes its stride and extent, and constructs a reduced output shape by dropping that dimension.
- It allocates result storage when missing and iterates across every orthogonal slice using a manual multidimensional counter.
- Each slice scan chooses the 1-based minimum location, with floating-point bootstrap logic for NaN-capable builds and `back` controlling tie direction.
- `mminloc1_16_r8` adds array-mask handling and returns zero when no true mask values exist in a slice.
- `sminloc1_16_r8` handles scalar masks by either delegating or emitting a zero-filled reduced result.

## Dependencies
- `libgfortran.h` for descriptors, allocation, runtime diagnostics, logical mask conversion, and prototype export support.
- `<assert.h>` included by the generator template.

## Integration points
- Backs common double-precision `MINLOC` usage in libgfortran when callers request `INTEGER(16)` indices.
- Works with descriptor-based sections and non-contiguous layouts, not just packed arrays.
- Part of the shared numeric `minloc1_16_*` generated family, so cross-file consistency is intentional.

## Risks
- Floating-point edge cases such as NaNs and ties are macro- and target-sensitive.
- Manual dimension-collapsing logic can mis-shape outputs if the generator drifts from descriptor ABI expectations.
- Mask traversal correctness depends on byte-stride metadata separate from the source-element stride.

## Test/build signals
- Build guard: `HAVE_GFC_REAL_8 && HAVE_GFC_INTEGER_16`.
- Strong tests include NaN-containing slices, repeated equal minima under both `back` settings, masked slices with no selected elements, and false scalar masks.
- Invalid `DIM` and mismatched return shapes under bounds checking surface through explicit runtime errors.
