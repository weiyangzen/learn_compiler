# Research: sources/gcc/libgfortran/generated/sum_r4.c

## Purpose
Implements the `REAL(4)` specialization of the Fortran `SUM` intrinsic inside libgfortran. The file exports `sum_r4`, `msum_r4`, and `ssum_r4` for the unmasked path, array-mask path, and scalar-mask fast path.

## Important APIs/Data Structures
- Uses `gfc_array_r4`, `GFC_REAL_4`, `gfc_array_l1`, and `index_type`.
- Descriptor access goes through `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Runtime helpers include `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `compile_options.bounds_check`, and `export_proto`.
- `count`, `extent`, `sstride`, `dstride`, and `mstride` implement the generic multidimensional loop.

## Control Flow
- `sum_r4` validates the reduction dimension, computes the reduced descriptor, allocates the result if `base_addr` is null, and accumulates a strided source line into `GFC_REAL_4 result` for every destination coordinate.
- `msum_r4` falls back to `sum_r4` when `mask == NULL`; otherwise it converts logical storage to byte-addressable form, checks mask/source extents in bounds-check mode, and sums only the elements with true mask entries.
- `ssum_r4` treats null/true scalar masks as the plain reduction and false scalar masks as an output-shape construction plus all-zero fill.

## Dependencies
- Depends on `libgfortran.h` for descriptors, allocation, error reporting, and logical conversion.
- Compiled behind `#if defined (HAVE_GFC_REAL_4) && defined (HAVE_GFC_REAL_4)`.
- The generated `HAVE_BACK_ARG` conditional changes the internal plain-reduction path.

## Integration Points
- Used by gfortran lowering for `SUM` over `REAL(4)` arrays.
- Populates or validates return descriptors according to the shared libgfortran ABI.
- The masked variants integrate with the runtime logical descriptor representation and bounds-check subsystem.

## Risks
- Summation stays in `GFC_REAL_4`, so rounding error and special-value propagation follow single-precision behavior.
- Descriptor inconsistencies remain a key correctness risk despite the explicit checks.
- The `HAVE_BACK_ARG` variation makes the exact signature expectations configuration-dependent.

## Test/Build Signals
- Generated runtime source file with no self-test logic.
- Build viability depends on `HAVE_GFC_REAL_4` and the standard libgfortran support layer.
- Explicit runtime failures cover invalid dimensions, return-rank mismatches, unsupported logical kinds, and checked extent mismatches.
