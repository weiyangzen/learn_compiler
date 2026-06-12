# Research: sources/gcc/libgfortran/generated/maxval_m4.c

## Purpose
Implements dimension-reducing `MAXVAL` for unsigned `GFC_UINTEGER_4` arrays.

## Important APIs/data structures
- Exported entry points: `maxval_m4`, `mmaxval_m4`, `smaxval_m4`.
- Uses `gfc_array_m4` for source and result descriptors plus `gfc_array_l1` for masks.
- Result initialization defaults to zero unless an unsigned infinity macro is present.
- Traversal state is held in descriptor-derived count/extent/stride arrays.

## Control flow
- `maxval_m4` validates `DIM`, allocates or validates the reduced-rank result array, and computes the maximum unsigned value per slice.
- `mmaxval_m4` adds array-mask filtering and returns the zero/default result for slices with no selected elements.
- `smaxval_m4` handles false scalar masks by shaping and zero-filling the output array.

## Dependencies
- `libgfortran.h` for descriptors, allocation, bounds checking, runtime errors, and mask conversion.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_4) && defined(HAVE_GFC_UINTEGER_4)`.

## Integration points
- Used by lowered `MAXVAL` calls on this unsigned runtime type.
- Conforms to the shared generated reduction ABI for libgfortran intrinsics.

## Risks
- Zero fallback can hide the distinction between “empty selection” and “real maximum is zero.”
- Descriptor mismatch bugs would surface as traversal errors or bounds-check failures.
- The code inherits generic preprocessor branches from the shared generator.

## Test/build signals
- No standalone tests are bundled.
- Compiles only when unsigned kind-4 support is available.
- Strong regression signals include false masks, preallocated output descriptors, and slices containing only zero values.
