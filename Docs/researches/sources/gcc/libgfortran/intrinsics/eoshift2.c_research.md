# Research: sources/gcc/libgfortran/intrinsics/eoshift2.c

## Purpose
This file implements the `EOSHIFT` intrinsic variant where the boundary fill is supplied as an array descriptor rather than a scalar.

## Important APIs/Data Structures
The core worker is `eoshift2`, with `DEFINE_EOSHIFT(N)` generating integer-kind-specific and character-specific wrappers. In addition to source and result descriptor state, it tracks a third descriptor walk for the boundary array through `bstride[]`, `bstride0`, and `bptr`.

## Control Flow
After allocating or validating the result descriptor, the function computes source, destination, and bound strides for every dimension except the shifted one. It copies the still-visible portion of the source section, then fills the vacated prefix or suffix either from the current boundary element or from a default filler if `bound` is null. All three descriptor cursors advance in lockstep across remaining dimensions.

## Dependencies
It depends on `libgfortran.h`, `<string.h>`, descriptor helpers, and the same bounds-check infrastructure as `eoshift0.c`.

## Integration Points
This is the array-boundary sibling to `eoshift0.c`, used when front-end lowering supplies a conformable boundary array. Character wrappers again specialize the default filler to blanks.

## Risks
There is no separate conformity validation in this file; it assumes the front end/runtime contract already ensures compatible bound-array shape. Because three independent descriptor streams are updated together, stride bugs or null-boundary handling mistakes would be easy to miss without targeted tests.

## Test/Build Signals
Tests should cover shifts in both directions, explicit boundary arrays with nonunit strides, absent boundaries falling back to fill values, and multidimensional traversal across all descriptors.
