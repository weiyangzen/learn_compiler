# Research: sources/gcc/libgfortran/generated/norm2_r17.c

## Purpose
`norm2_r17` is the generated libgfortran worker for the Fortran `NORM2` intrinsic over `REAL(17)` arrays. It reduces one selected dimension of a descriptor-backed array and either allocates the destination descriptor or fills a caller-supplied result descriptor with the per-slice Euclidean norm.

## Important APIs/Data Structures
- `norm2_r17( gfc_array_r17 *retarray, gfc_array_r17 *array, const index_type *pdim )` is the exported entry point for this kind specialization.
- `gfc_array_r17`, `GFC_REAL_17`, and `index_type` carry the descriptor metadata and element type used throughout the reduction.
- `count`, `extent`, `sstride`, and `dstride` hold the multidimensional traversal state after the chosen reduction dimension has been removed from the output rank.
- `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, and `bounds_ifunction_return` provide descriptor introspection, allocation, and contract enforcement.
- This file resolves its norm kernel through `__*ieee128`, `*f128`, or `*q` math entry points chosen by `MATHFUNC`.

## Control Flow
The function converts the 1-based Fortran `DIM` argument to a zero-based index, rejects out-of-range dimensions with `runtime_error`, and loads the extent and stride for the reduced dimension into `len` and `delta`. It then builds the source-stride and extent tables for every surviving dimension, allocating `retarray` when `base_addr` is null or validating the caller-supplied descriptor when bounds checking is enabled. The main loop walks every output slice, traverses `len` elements along `delta`, and uses the scaled sum-of-squares scheme (`scale` plus `result`) before applying `sqrt`; after each slice, the generic multidimensional counter logic advances both the source and destination base pointers.

## Dependencies
This implementation depends on `libgfortran.h` for descriptor macros, the `compile_options.bounds_check` flag, allocation helpers, and runtime diagnostics. The reduction body also depends on the target C math library entry points selected by `MATHFUNC`, and on the generated `HAVE_GFC_REAL_17` gate so the symbol is only emitted for supported runtime kinds.

## Integration Points
The GCC front end lowers descriptor-based `REAL(17)` `NORM2` calls to `norm2_r17` when the intrinsic cannot be folded or scalarized away at compile time. The descriptor layout and counter logic match other libgfortran transformational reductions, so this file participates in the shared runtime contract for assumed-shape arrays, rank remapping, and optional result allocation.

## Risks
Negative extents are normalized to zero and empty reductions store zero, so shape bugs in the caller can collapse silently into an empty result instead of iterating. The preprocessor guard still carries generated `FIXME` markers, which makes this specialization more configuration-sensitive than the lower-kind files. The loop also assumes descriptor strides and extents are internally consistent; there is no local recovery if a corrupted descriptor points outside the allocated object.

## Test/Build Signals
The guard currently contains generated `FIXME` placeholders (`&& 1`), so successful compilation depends on the target providing one of the quad-precision math naming schemes that the macro selects. At runtime, `compile_options.bounds_check` exercises the descriptor-validation path, and dimension mistakes surface through the explicit `runtime_error` strings for incorrect `DIM` values or return-array rank mismatches.
