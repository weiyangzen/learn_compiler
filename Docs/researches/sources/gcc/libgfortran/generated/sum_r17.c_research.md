# Research: sources/gcc/libgfortran/generated/sum_r17.c

## Purpose
Implements the libgfortran `SUM` specialization for the `gfc_array_r17` / `GFC_REAL_17` floating-point kind. It provides `sum_r17`, `msum_r17`, and `ssum_r17` for plain reductions and the two mask forms.

## Important APIs/Data Structures
- Main types are `gfc_array_r17`, `GFC_REAL_17`, `gfc_array_l1`, and `index_type`.
- Descriptor operations rely on `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Runtime services are `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `compile_options.bounds_check`, and `export_proto`.
- Temporary arrays `count`, `extent`, `sstride`, `dstride`, and `mstride` carry the rank-independent traversal state.

## Control Flow
- `sum_r17` validates `pdim`, derives the reduced shape, allocates the return array when needed, and accumulates the selected dimension into one `GFC_REAL_17 result` per destination point.
- `msum_r17` reuses `sum_r17` for null masks and otherwise walks the source slice and mask slice together, adding only masked-in elements.
- `ssum_r17` handles scalar masks by either forwarding to the plain reduction or allocating/validating the destination and writing zeros when the mask is false.

## Dependencies
- All runtime contracts are provided by `libgfortran.h`.
- Compilation is gated by `#if defined (HAVE_GFC_REAL_17) && defined (HAVE_GFC_REAL_17)`.
- The file contains a generator-controlled `HAVE_BACK_ARG` branch around the plain-sum path.

## Integration Points
- Integrated into gfortran lowering for `SUM` on this extended real kind.
- Uses the shared descriptor ABI and bounds-check logic of libgfortran.
- Exposes separate entry points so the frontend can pick the unmasked, array-masked, or scalar-masked implementation directly.

## Risks
- Precision and NaN/Inf behavior are limited to `GFC_REAL_17`; there is no higher-precision accumulator.
- Correct traversal assumes descriptor extents and strides are valid and mutually consistent.
- The build-time `HAVE_BACK_ARG` split increases sensitivity to ABI/configuration mismatches.

## Test/Build Signals
- Generated runtime source with no local tests.
- Buildability depends on `HAVE_GFC_REAL_17` and the surrounding libgfortran runtime support.
- Error paths exist for bad dimensions, bad logical-mask sizes, return-rank mismatches, and bounds-check extent failures.
