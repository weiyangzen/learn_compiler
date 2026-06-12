# Research: sources/gcc/libgfortran/generated/minloc0_8_i1.c

## Purpose
- This generated source implements full-array `MINLOC` for `INTEGER(1)` arrays and returns one-based coordinates as `INTEGER(8)`.
- It exports `minloc0_8_i1`, `mminloc0_8_i1`, and `sminloc0_8_i1`.

## Important APIs/Data Structures
- `gfc_array_i1 *array` is the source descriptor over `GFC_INTEGER_1`.
- `gfc_array_i8 *retarray` is the rank-length output descriptor storing `GFC_INTEGER_8` coordinates.
- `GFC_DESCRIPTOR_*` macros plus `count[]`, `extent[]`, `sstride[]`, and `mstride[]` implement the generated traversal.
- `gfc_array_l1 *mask` is normalized through `GFOR_POINTER_TO_L1` for the array-masked variant.

## Control Flow
- The routines validate rank, lazily allocate the destination, and zero-fill for empty extents.
- `minloc0_8_i1` initializes `minval` from `GFC_INTEGER_1_INFINITY` or `GFC_INTEGER_1_HUGE`, scans for the smallest signed element, and uses `back` to decide tie replacement behavior.
- `mminloc0_8_i1` adds element-wise masking and uses an all-zero result to represent “no masked candidate selected.”
- `sminloc0_8_i1` handles scalar masks by either calling the unmasked kernel or returning zeros.

## Dependencies
- `libgfortran.h` provides descriptor access, allocation, runtime errors, logical mask conversion, and symbol exports.
- `<assert.h>` is included by the template but not materially used.
- The specialization is gated by `HAVE_GFC_INTEGER_1 && HAVE_GFC_INTEGER_8`.

## Integration Points
- GCC lowers `MINLOC` over `INTEGER(1)` arrays to these helpers when the result kind is `INTEGER(8)`.
- The output descriptor is allocated internally if the caller leaves `retarray->base_addr` null.
- This file mirrors the same template logic used across the integer, unsigned, and real `minloc0_8_*` family.

## Risks
- The array-masked numeric `BACK` loop again appears to advance only `base` in the inner scan, which could desynchronize the mask stream from the data stream.
- The reduction depends entirely on descriptor stride correctness for non-contiguous array sections.
- Generated duplication makes it easy for a subtle template bug to affect every `INTEGER(8)` result specialization at once.

## Test/Build Signals
- `export_proto` exposes the three runtime entry points.
- Good tests should exercise high-rank arrays, negative values, ties under `BACK`, array masks, scalar masks, and empty extents.
- The file has no standalone harness; meaningful validation comes from libgfortran intrinsic tests on targets with 1-byte and 8-byte integer kinds.
