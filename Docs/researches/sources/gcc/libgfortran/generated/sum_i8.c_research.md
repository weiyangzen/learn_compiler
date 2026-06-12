# Research: sources/gcc/libgfortran/generated/sum_i8.c

## Purpose
Implements the libgfortran `SUM` specialization for `gfc_array_m8` / `GFC_UINTEGER_8`. It provides the standard trio of entry points: `sum_i8`, `msum_i8`, and `ssum_i8`.

## Important APIs/Data Structures
- Uses `gfc_array_m8`, `GFC_UINTEGER_8`, `gfc_array_l1`, and `index_type`.
- Descriptor math depends on `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Runtime helpers include `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `compile_options.bounds_check`, and `export_proto`.
- Traversal state is stored in `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control Flow
- `sum_i8` computes the output rank by removing the requested dimension, allocates or validates the result descriptor, and accumulates one reduction slice at a time into `GFC_UINTEGER_8 result`.
- `msum_i8` either reuses the plain reducer when no mask is passed or iterates source and mask together, summing only where `*msrc` is true.
- `ssum_i8` short-circuits the scalar-mask case: null/true masks call the plain reducer, while false masks allocate/validate the destination and fill zeros.

## Dependencies
- Pulls all runtime contracts from `libgfortran.h`.
- The file is compiled only under `HAVE_GFC_UINTEGER_8`; the duplicated guard is template-generated.
- `HAVE_BACK_ARG` affects the generated call form around `sum_i8`.

## Integration Points
- Integrated into gfortran lowering for `SUM` on this runtime integer kind.
- Cooperates with libgfortran descriptor setup when the caller leaves `retarray` unallocated.
- The masked entry point assumes the logical descriptor can be normalized with `GFOR_POINTER_TO_L1`.

## Risks
- No widened accumulation means overflow behavior is limited to `GFC_UINTEGER_8`.
- Descriptor rank/extent/stride integrity is a hard requirement for correct traversal.
- Build-time ABI variation via `HAVE_BACK_ARG` is a maintenance sensitivity.

## Test/Build Signals
- Generated runtime implementation with no local test hooks.
- Build requires `HAVE_GFC_UINTEGER_8` and the standard libgfortran infrastructure.
- Runtime diagnostics cover bad dimensions, wrong return rank, unsupported logical kinds, and bounds-check extent failures.
