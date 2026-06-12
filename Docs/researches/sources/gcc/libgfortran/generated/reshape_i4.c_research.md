# Research: sources/gcc/libgfortran/generated/reshape_i4.c

## Purpose
Provides the `RESHAPE` intrinsic implementation for `GFC_INTEGER_4` arrays in libgfortran. Its job is to construct the result descriptor and copy elements into the requested shape, drawing from `PAD` after `SOURCE` is consumed.

## Important APIs/data structures
The exported symbol is `reshape_4`, operating on `gfc_array_i4` descriptors for the destination, source, and optional pad array. `shape` and `order` are passed through a local one-dimensional `shape_type`, and the code uses descriptor helpers, `xmallocarray`, `runtime_error`, `reshape_packed`, and the `compile_options.bounds_check` validation path.

## Control flow
The function first derives the requested rank and extents from `shape`, normalizing nonpositive dimensions to zero. It allocates `ret` if the caller left `base_addr` null, validates extents, source size, and `ORDER` uniqueness when bounds checking is active, then either delegates to `reshape_packed` for fully contiguous operands or performs explicit multidimensional pointer walking with a source-to-pad handoff.

## Dependencies
Depends on `libgfortran.h` for the descriptor ABI, allocation helpers, assertions, and diagnostics. The implementation is compiled only when `HAVE_GFC_INTEGER_4` is defined.

## Integration points
This is the common 32-bit integer reshape entry point used by lowered Fortran `RESHAPE` calls. It is tightly coupled to libgfortran’s descriptor layout and the shared packed-copy helper used across generated reshape files.

## Risks
Incorrect descriptor metadata can break the manual counter loops or make the contiguity fast path unsafe. The file also aborts if both source and pad are empty after reaching the slow path, so front-end and runtime invariants around legal reshape inputs matter.

## Test/build signals
The code is plainly generated from the libgfortran intrinsic templates, which reduces per-file divergence risk. No tests are embedded here; expected validation comes from libgfortran intrinsic regression tests for integer(kind=4) reshape semantics, especially order permutations and padding behavior.
