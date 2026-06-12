# Research: sources/gcc/libgfortran/generated/minloc1_16_i2.c

## Purpose
This generated runtime file implements `MINLOC` reduced along one dimension for `INTEGER(2)` arrays, returning `INTEGER(16)` positions for each non-reduced slice. It exports the plain, array-masked, and scalar-masked entry points `minloc1_16_i2`, `mminloc1_16_i2`, and `sminloc1_16_i2`.

## Important APIs/data structures
- Source values are read through `gfc_array_i2` / `const GFC_INTEGER_2 *`; results are stored in `gfc_array_i16`.
- Slice iteration state uses per-dimension arrays `count`, `extent`, `sstride`, `dstride`, and `mstride`.
- Minimum initialization relies on `GFC_INTEGER_2_INFINITY` or `GFC_INTEGER_2_HUGE`.
- `GFC_DESCRIPTOR_STRIDE_BYTES(mask, ...)` allows byte-based movement through logical mask storage independent of logical kind width.

## Control flow
- The main reducer validates `DIM`, computes the reduced rank, reduction length, and stride, then builds the output shape by omitting the chosen dimension.
- It allocates the result descriptor on demand and returns immediately if any remaining output extent is non-positive.
- For each slice, it scans the reduced axis and records the 1-based index of the smallest value, using `back` to choose last-match or first-match tie semantics.
- The masked reducer converts the mask payload to `LOGICAL(1)`, finds the first masked-in element to seed the running minimum, and returns zero when no element in a slice is selected.
- The scalar-mask wrapper bypasses all source reads when the scalar mask is false and instead emits a zero-filled result array of the correct reduced shape.

## Dependencies
- `libgfortran.h` for descriptor accessors, allocation, runtime diagnostics, and logical mask conversion.
- `<assert.h>` for template-level support.

## Integration points
- Implements one instantiation of the common `minloc1_16_*` libgfortran reducer family used by Fortran front-end lowering.
- Interacts with descriptor-based callers that may pass in preallocated result arrays or omitted masks.
- Depends on build-time availability of both `INTEGER(2)` and `INTEGER(16)` runtime types.

## Risks
- The reduced-rank descriptor construction assumes the caller passes a source rank of at least one; invalid rank/`DIM` combinations are guarded only at runtime.
- Masked logic has two-phase minimum selection, so regressions in the first-true search would break all-false and NaN-like edge behavior.
- The file is generated, so local edits are brittle unless the template source is updated too.

## Test/build signals
- Build guard: `#if defined (HAVE_GFC_INTEGER_2) && defined (HAVE_GFC_INTEGER_16)`.
- Runtime checks reveal expected failure modes for invalid dimensions, bad return shapes, and funny-sized logical masks.
- Good tests include zero-length reduced axes, non-contiguous slices, masked-out slices, and tie-breaking under both `back` values.
