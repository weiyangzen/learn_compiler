# Research: sources/gcc/libgfortran/generated/findloc1_r8.c

## Purpose
Implements the `REAL(8)` specialization of `FINDLOC` with a `DIM` argument. It computes one result index per slice orthogonal to the reduced dimension and supports both array and scalar masks.

## Important APIs/Data Structures
- `findloc1_r8`, `mfindloc1_r8`, `sfindloc1_r8`.
- `gfc_array_r8`, `gfc_array_l1`, `gfc_array_index_type`.
- Descriptor manipulation and runtime services from `libgfortran.h`, including allocation and bounds checking.

## Control Flow
The unmasked routine derives the reduced traversal plan from the source descriptor: validate dimension, determine searched-axis length and stride, compute extents/strides for remaining axes, and prepare the destination descriptor. It then iterates over all slices and performs a linear search for an exact `REAL(8)` match, either from the front or from the back. Each output element becomes the first matching 1-based position or `0`.

The masked variant uses the same slice traversal but moves through the logical mask in parallel using byte strides and only accepts masked elements. The scalar-mask variant delegates on true and performs explicit zero-fill on false while still honoring result-shape requirements.

## Dependencies
Uses `libgfortran.h`, `<assert.h>`, and is enabled only when `HAVE_GFC_REAL_8` is defined. It depends on generic runtime facilities rather than any local helper functions.

## Integration Points
Acts as the double-precision member of the generated `findloc1_*` family. Front-end generated calls for `REAL(8)` arrays map here, and all interactions happen through standard libgfortran descriptors.

## Risks
Like the other real-kind variants, exact equality is the main semantic sharp edge. Performance is also strictly linear in the searched dimension for every slice. Generated code duplication means fixes typically need to be propagated across many sibling files.

## Test/Build Signals
`#if defined (HAVE_GFC_REAL_8)` is the build gate. Symbol export macros and `compile_options.bounds_check` branches indicate ABI exposure and runtime validation support.
