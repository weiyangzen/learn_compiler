# Research: sources/gcc/libgfortran/generated/reshape_c8.c

## Purpose
Implements the libgfortran `RESHAPE` intrinsic specialization for `GFC_COMPLEX_8` elements. It builds or validates the destination descriptor, remaps elements from `SOURCE`, and falls back to `PAD` when the source does not provide enough values.

## Important APIs/data structures
Uses `gfc_array_c8` descriptors for `ret`, `source`, and `pad`, plus a local `shape_type` defined as `GFC_FULL_ARRAY_DESCRIPTOR(1, index_type)` for `shape` and `order`. The exported entry point is `reshape_c8`, and the implementation relies on descriptor macros such as `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_RANK`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `reshape_packed`, and `compile_options.bounds_check`.

## Control flow
The routine reads the requested result rank from `shape`, rejects rank mismatches, and normalizes nonpositive shape elements to zero while tracking an empty-result fast path. It allocates `ret` when needed, computes packed-layout metadata for result, source, and pad, uses `reshape_packed` when all three arrays are contiguous, and otherwise walks the descriptors with explicit counters, switching from `source` to `pad` when the source is exhausted.

## Dependencies
Depends on `libgfortran.h` for descriptor definitions, allocation helpers, assertions, and runtime diagnostics. The file is compiled only when `HAVE_GFC_COMPLEX_8` is available.

## Integration points
This specialization is one member of the generated `RESHAPE` family used by the front end when a complex(kind=8) reshape call is lowered to libgfortran. It integrates with the runtime descriptor model and shares the generic packed-copy helper used by other generated element kinds.

## Risks
The main failure points are malformed `ORDER` permutations, mismatched destination extents, and a source that is too small when `PAD` is absent or empty under bounds checking. The manual multidimensional counter logic is also sensitive to descriptor stride/extent correctness, especially when switching from source traversal to pad cycling.

## Test/build signals
The file is clearly generated and follows the standard libgfortran intrinsic template rather than containing local ad hoc logic. There are no in-file tests; build coverage comes from successful compilation with `HAVE_GFC_COMPLEX_8` and runtime Fortran intrinsic tests that exercise `RESHAPE` on complex(kind=8) arrays, including noncontiguous, ordered, empty, and padded cases.
