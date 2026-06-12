# Research: sources/gcc/libgfortran/generated/reshape_r16.c

## Purpose
Implements the libgfortran `RESHAPE` intrinsic specialization for `GFC_REAL_16`. It constructs a result array of caller-specified shape from a real(kind=16) source and optional pad array.

## Important APIs/data structures
Exports `reshape_r16` and manipulates `gfc_array_r16` descriptors for the value arrays. A local `shape_type` models the one-dimensional `shape` and `order` vectors, and the implementation depends on descriptor macros, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `GFC_ASSERT`, `reshape_packed`, and `compile_options.bounds_check`.

## Control flow
The routine computes the destination rank from `shape`, verifies it against `ret`, and tracks whether any requested extent forces an empty result. It allocates `ret` on demand, validates extents/source size/permutation when bounds checking is enabled, then either performs a contiguous packed copy or iterates with explicit rank counters over the destination and source/pad descriptors.

## Dependencies
Requires `libgfortran.h` and is built only when `HAVE_GFC_REAL_16` is defined. That guard makes the file relevant only on targets with the corresponding extended real support.

## Integration points
This file is part of the generated reshape specialization matrix that libgfortran exposes to lowered intrinsic calls. It shares the same descriptor contracts and fast-path helper used by the other reshape kinds.

## Risks
The main risks are target availability for `REAL(16)`, invalid `ORDER` contents, and mismatched descriptor metadata that can corrupt the manual multidimensional traversal. Source underfill without valid `PAD` data also leads to runtime errors under bounds checking.

## Test/build signals
The implementation matches the generated template used across libgfortran, which lowers maintenance variance. There are no explicit tests here, so build and runtime signal must come from guarded target builds and libgfortran reshape regressions covering high-precision real arrays.
