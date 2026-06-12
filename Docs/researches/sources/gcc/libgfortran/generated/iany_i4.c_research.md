# Research: sources/gcc/libgfortran/generated/iany_i4.c
## Purpose
This generated runtime file implements the Fortran `IANY` reduction for `INTEGER(4)` arrays. It covers the plain reduction (`iany_i4`), array-mask form (`miany_i4`), and scalar-mask form (`siany_i4`).

## Important APIs/data structures
The key descriptors are `gfc_array_i4` for source/result arrays and `gfc_array_l1` for array masks. The implementation relies on `index_type` work arrays for `count`, `extent`, `sstride`, `dstride`, and `mstride`, plus descriptor helpers such as `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`. Runtime services include `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`.

## Control flow
`iany_i4` validates the 1-based `DIM`, converts it to zero-based indexing, computes the reduction length/stride along that dimension, and builds the result shape by removing the reduced axis. It allocates `retarray` when needed, or bounds-checks a preallocated result, then walks the outer iteration space with an odometer-style loop and reduces each slice with bitwise OR, writing zero for empty reductions. `miany_i4` mirrors that logic but also normalizes the logical mask kind, advances a parallel mask cursor, and ORs only elements whose mask entry is true. `siany_i4` fast-paths to `iany_i4` when the scalar mask is absent or true; when false, it allocates or validates the result descriptor and fills the entire result with zeros without scanning the source array.

## Dependencies
The file includes `libgfortran.h` and is compiled under `#if defined (HAVE_GFC_INTEGER_4) && defined (HAVE_GFC_INTEGER_4)`, which is effectively a redundant double-check for `INTEGER(4)` support. Masked code paths also depend on `HAVE_BACK_ARG` and optionally `HAVE_GFC_LOGICAL_16`.

## Integration points
This is part of libgfortran’s intrinsic-runtime surface used by compiler-lowered transformational intrinsic calls. The ability to allocate the result descriptor internally lets frontend-generated callers pass either an unallocated result or a pre-shaped destination.

## Risks
Bad `DIM` values, rank mismatches, or mask extent mismatches raise runtime errors, and those checks become more extensive when bounds checking is enabled. Correct masked behavior depends on the descriptor-reinterpretation path that converts arbitrary logical kinds to `GFC_LOGICAL_1` byte addressing. The scalar-false path intentionally ignores the source array and returns all zeros, which is correct for `IANY` but easy to overlook during debugging.

## Test/build signals
There are no local tests in the file. Build visibility depends on `HAVE_GFC_INTEGER_4`, and runtime diagnostics mention `IANY`, which provides a clear signal when descriptor metadata or `DIM` arguments are invalid.
