# Research: sources/gcc/libgfortran/generated/maxval_i8.c

## Purpose
Implements `MAXVAL` reductions along `DIM` for signed `INTEGER(8)` arrays.

## Important APIs/data structures
- Exported entry points: `maxval_i8`, `mmaxval_i8`, `smaxval_i8`.
- Uses `gfc_array_i8` for source/result descriptors and `gfc_array_l1` for masks.
- Slice traversal is represented by descriptor-derived stride and extent arrays.
- Result initialization uses `-GFC_INTEGER_8_INFINITY` when available, otherwise `(-GFC_INTEGER_8_HUGE-1)`.

## Control flow
- `maxval_i8` validates the reduction dimension, allocates or checks the reduced-rank destination descriptor, then computes a maximum for each slice.
- `mmaxval_i8` adds mask traversal and sentinel fallback when no masked element is selected.
- `smaxval_i8` handles scalar false masks by allocating/validating the output shape and filling the full result with the sentinel minimum.

## Dependencies
- `libgfortran.h` provides all descriptor, allocation, bounds-check, and mask facilities.
- Build guard: `#if defined(HAVE_GFC_INTEGER_8) && defined(HAVE_GFC_INTEGER_8)`.

## Integration points
- Used by lowered `MAXVAL` calls on 64-bit integer arrays.
- Fits the common generated reduction interface in libgfortran.

## Risks
- Result sentinels for empty or fully masked slices are legitimate numeric values, so downstream interpretation depends on intrinsic semantics.
- The code is generated and heavily stride-based; subtle descriptor corruption would produce hard-to-debug misreads.
- Shared-template branches for optional NaN-like macros make the control flow less obvious than the plain numeric intent.

## Test/build signals
- No standalone tests are present.
- Compiles only when 64-bit integer runtime support is enabled.
- Important regression cases are all-false masks, negative-only input, and preallocated result descriptors with mismatched shapes.
