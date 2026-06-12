# Research: sources/gcc/libgfortran/generated/all_l1.c

## Purpose
Implements the transformational `ALL` intrinsic for a logical result of kind 1. It reduces one dimension of a logical array and produces a rank-minus-one result array.

## Important APIs/Data Structures
- Exported entry point `all_l1(gfc_array_l1 *retarray, gfc_array_l1 *array, const index_type *pdim)`.
- GCC Fortran descriptor helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`.
- Runtime helpers: `xmallocarray`, `runtime_error`, `internal_error`, `compile_options.bounds_check`, `GFOR_POINTER_TO_L1`.

## Control Flow
The function converts `DIM` to zero-based indexing, derives the result rank, and captures source extents/strides excluding the reduced dimension. If the caller did not preallocate `retarray`, it computes descriptor bounds and allocates storage; otherwise it validates rank and extents when bounds checking is enabled. It normalizes the source logical base pointer to kind-1 view, then walks every destination section with a manual multidimensional counter. For each section, it scans the reduced axis and short-circuits to `0` as soon as any element is false; empty reductions produce true.

## Dependencies
- Compiled only under `HAVE_GFC_LOGICAL_1`.
- Uses the common libgfortran descriptor ABI from `libgfortran.h`.

## Integration Points
- Exposed through `export_proto(all_l1)` for runtime dispatch from compiled Fortran `ALL(..., DIM=...)` calls.
- Relies on source descriptors that may store logical kinds 1, 2, 4, 8, and optionally 16, but always writes kind-1 results.

## Risks
- Manual stride/count arithmetic is sensitive to malformed descriptors.
- Empty extents return true by definition; regressions here would change language semantics.
- Source kind normalization rejects unexpected logical sizes with `internal_error`.

## Test/Build Signals
- Presence of `HAVE_GFC_LOGICAL_1` gates compilation.
- Bounds-check builds should surface descriptor mismatches through runtime errors.
- Correct behavior is signaled by reduction results preserving all non-reduced extents and by empty-slice results being true.
