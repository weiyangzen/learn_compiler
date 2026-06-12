# Research: sources/gcc/libgfortran/generated/reshape_i8.c

## Purpose
Implements the `RESHAPE` intrinsic specialization for `GFC_INTEGER_8` arrays. It converts a source descriptor into a destination descriptor with a caller-specified shape and optional ordering/padding.

## Important APIs/data structures
Exports `reshape_8` and uses `gfc_array_i8` descriptors for value storage, plus a one-dimensional `shape_type` descriptor for `shape` and `order`. The implementation depends on descriptor rank/extent/stride macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `reshape_packed`, and `compile_options.bounds_check`.

## Control flow
The routine validates rank agreement between `shape` and `ret`, computes result extents, and short-circuits on an empty result. After optional destination allocation it validates the destination extents, source capacity, and order permutation, then chooses between a contiguous `reshape_packed` fast path and a slower explicit nested traversal that wraps through source values and then pad values.

## Dependencies
The only include is `libgfortran.h`, which supplies the runtime descriptor machinery and helper routines. Compilation requires `HAVE_GFC_INTEGER_8`.

## Integration points
This file participates in the generated libgfortran reshape family and serves lowered Fortran integer(kind=8) intrinsic calls. It shares behavior and helper contracts with the other kind-specialized reshape implementations.

## Risks
As with the sibling files, correctness relies on descriptor metadata being internally consistent. Bounds-check failures, bad `ORDER` contents, or insufficient source data without a usable pad array are the main user-visible runtime hazards.

## Test/build signals
The implementation follows the standard generated reshape skeleton, which is a signal that maintenance is template-driven. There are no file-local tests; practical coverage must come from libgfortran runtime tests that exercise 64-bit integer reshape operations on contiguous and strided arrays.
