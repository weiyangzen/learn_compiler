# Research: sources/gcc/libgfortran/generated/reshape_i16.c

## Purpose
Implements the libgfortran `RESHAPE` intrinsic specialization for `GFC_INTEGER_16` arrays. It produces a reshaped destination array from `SOURCE`, optionally filling trailing elements from `PAD`.

## Important APIs/data structures
The file exports `reshape_16` and works on `gfc_array_i16` descriptors for `ret`, `source`, and `pad`. `shape` and `order` use the local one-dimensional `shape_type` descriptor, and the implementation depends on `GFC_DESCRIPTOR_*` macros, `GFC_DIMENSION_SET`, `xmallocarray`, `reshape_packed`, `runtime_error`, `GFC_ASSERT`, and `compile_options.bounds_check`.

## Control flow
`reshape_16` reads the target rank from `shape`, validates that `ret` has the same rank, and records whether any requested extent is zero. It allocates the destination descriptor if needed, validates source size and `ORDER` contents under bounds checking, takes a packed-copy fast path for contiguous layouts, and otherwise performs nested counter-based iteration that wraps through `SOURCE` and then repeatedly through `PAD`.

## Dependencies
Depends on `libgfortran.h` for descriptor metadata, memory allocation, and error handling. Compilation is gated by `HAVE_GFC_INTEGER_16`.

## Integration points
This file is the 16-byte integer member of the generated `RESHAPE` runtime family. GCC’s Fortran front end can route integer(kind=16) reshape calls here when lowering intrinsic operations to libgfortran entry points.

## Risks
Integer(kind=16) support is target-dependent, so portability is governed by the compile guard. Runtime risks are incorrect destination descriptors, invalid `ORDER` vectors, and source exhaustion without usable padding; the fallback manual traversal also has the usual sensitivity to noncontiguous descriptor metadata.

## Test/build signals
The generated structure matches the other libgfortran reshape specializations, which is a good consistency signal. There are no local tests in the file, so confidence comes from target builds with `HAVE_GFC_INTEGER_16` plus intrinsic regression coverage around padding, permutation, zero extents, and noncontiguous arrays.
