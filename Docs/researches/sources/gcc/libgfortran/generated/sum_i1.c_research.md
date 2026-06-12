# Research: sources/gcc/libgfortran/generated/sum_i1.c

## Purpose
Implements the libgfortran specialization of `SUM` for the runtime one-byte integer representation used here as `gfc_array_m1` / `GFC_UINTEGER_1`. It provides `sum_i1`, `msum_i1`, and `ssum_i1` for plain, array-masked, and scalar-masked reductions.

## Important APIs/Data Structures
- Core types are `gfc_array_m1`, `GFC_UINTEGER_1`, `gfc_array_l1`, and `index_type`.
- Descriptor access is done through `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Runtime support comes from `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `compile_options.bounds_check`, and `export_proto`.
- Loop state is held in `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control Flow
- `sum_i1` validates the reduction dimension, removes that dimension from the return descriptor, allocates the destination if necessary, and walks the reduced coordinate space while summing a strided line of `GFC_UINTEGER_1` values.
- `msum_i1` falls back to `sum_i1` when there is no mask; otherwise it converts the logical descriptor to byte-addressable form and only accumulates source elements whose corresponding mask entries are true.
- `ssum_i1` is a scalar-mask shortcut: true or null calls the plain reducer, while false constructs or validates the output shape and writes zero into every result slot.

## Dependencies
- Depends entirely on `libgfortran.h` for descriptor metadata, logical conversion helpers, allocation, and runtime diagnostics.
- The file is compiled only when `HAVE_GFC_UINTEGER_1` is defined; the duplicated `&& defined (HAVE_GFC_UINTEGER_1)` is a generator artifact.
- `HAVE_BACK_ARG` alters the generated plain-sum calling path.

## Integration Points
- Serves the gfortran frontend lowering for `SUM` on the matching integer kind/runtime representation.
- Integrates with libgfortran bounds-check mode when the caller provides a preallocated result descriptor.
- The masked entry point expects the mask descriptor to be shape-compatible with the source array.

## Risks
- Accumulation remains in `GFC_UINTEGER_1`, so there is no widening and overflow follows the runtime unsigned integer semantics.
- Invalid descriptors or mismatched extents can still break correctness outside the explicit checks.
- The generated `HAVE_BACK_ARG` branch indicates that ABI mismatches could surface if surrounding declarations drift.

## Test/Build Signals
- Generated runtime source with no file-local tests.
- Build viability depends on `HAVE_GFC_UINTEGER_1` plus the standard libgfortran descriptor/runtime layer.
- Runtime diagnostics cover invalid dimensions, unsupported logical kinds, result-rank mismatches, and mask/source extent mismatches when bounds checking is enabled.
