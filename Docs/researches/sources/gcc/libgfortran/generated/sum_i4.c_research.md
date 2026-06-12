# Research: sources/gcc/libgfortran/generated/sum_i4.c

## Purpose
Implements the generated libgfortran `SUM` specialization for `gfc_array_m4` / `GFC_UINTEGER_4`. The file contains `sum_i4`, `msum_i4`, and `ssum_i4` to cover unmasked reductions plus the two mask forms supported by the frontend.

## Important APIs/Data Structures
- Uses `gfc_array_m4`, `GFC_UINTEGER_4`, `gfc_array_l1`, and `index_type`.
- Descriptor queries and writes go through `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Runtime services include `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `compile_options.bounds_check`, and `export_proto`.
- The rank-independent loop state is carried by `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control Flow
- `sum_i4` validates the reduction axis, builds the reduced return descriptor, allocates if `retarray` is still unbound, and accumulates one strided slice per destination element.
- `msum_i4` delegates to the plain routine when `mask == NULL`; otherwise it normalizes logical storage to byte form and adds only values whose corresponding mask entries are true.
- `ssum_i4` avoids the full masked traversal for scalar masks by either calling `sum_i4` directly or writing zeros into the entire result when the scalar mask is false.

## Dependencies
- All descriptor and runtime behavior comes from `libgfortran.h`.
- The compile guard is `#if defined (HAVE_GFC_UINTEGER_4) && defined (HAVE_GFC_UINTEGER_4)`.
- `HAVE_BACK_ARG` introduces a generator-controlled variant in the plain-call path.

## Integration Points
- Serves the gfortran lowering path for `SUM` on the associated four-byte integer kind.
- Works with the frontend convention that a null `retarray->base_addr` means the runtime should populate shape metadata and allocate storage.
- Uses shared libgfortran bounds checking for both return descriptors and array-mask extent equality.

## Risks
- Arithmetic stays in `GFC_UINTEGER_4`; there is no widened accumulator.
- Incorrect incoming descriptors can still produce wrong traversal or memory misuse despite the explicit checks.
- The generated `HAVE_BACK_ARG` branch makes the exact ABI sensitive to build configuration.

## Test/Build Signals
- Generated C runtime source with no test scaffolding in the file.
- Build support requires `HAVE_GFC_UINTEGER_4` plus the libgfortran runtime layer.
- Error paths are explicit for invalid dimensions, wrong return rank, unsupported logical widths, and checked extent mismatches.
