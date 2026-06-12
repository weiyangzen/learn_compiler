# Research: sources/gcc/libgfortran/generated/iall_i4.c

## Purpose
Implements libgfortran's `IALL` reduction for `INTEGER(4)` arrays. It reduces one dimension by bitwise AND and returns a reduced-rank array of the same integer kind.

## Important APIs/Data Structures
- `iall_i4`, `miall_i4`, `siall_i4`.
- `gfc_array_i4` descriptors for input and output arrays.
- `gfc_array_l1` for array masks.
- Standard descriptor/runtime helpers from `libgfortran.h`.

## Control Flow
The routine validates the `DIM` argument, obtains the reduced-axis extent and stride, removes that axis from the traversal metadata for the result shape, and allocates or checks the return descriptor. It then iterates over each remaining slice, initializes the accumulator to `(GFC_INTEGER_4)-1`, ANDs in every element on the reduced axis, and writes the accumulated value. Empty reduced extents are stored as `0`.

The masked form advances a mask cursor in parallel using byte strides and only includes elements when the mask is true. The scalar-mask form either reuses the unmasked logic or shapes and zero-fills the output when the scalar mask is false.

## Dependencies
Requires `libgfortran.h` and `HAVE_GFC_INTEGER_4`. It uses shared allocation, diagnostics, and logical-mask normalization helpers from the runtime.

## Integration Points
This file is the default 32-bit integer member of the generated `IALL` family. Front-end lowered reduction calls over `INTEGER(4)` arrays are expected to bind to these entry points.

## Risks
The reduction loop is simple, but descriptor traversal is not; noncontiguous arrays rely entirely on stride math being correct. Template-derived preprocessor fragments referencing `HAVE_BACK_ARG` are visible here even though `IALL` has no back-search concept, which suggests maintenance risk in the generator pipeline.

## Test/Build Signals
The build guard is `#if defined (HAVE_GFC_INTEGER_4) && defined (HAVE_GFC_INTEGER_4)`. Bounds-check logic covers both return-array shape and mask/source extent agreement, and `export_proto` exposes the runtime ABI symbols.
