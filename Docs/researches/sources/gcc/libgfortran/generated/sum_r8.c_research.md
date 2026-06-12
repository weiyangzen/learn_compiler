# Research: sources/gcc/libgfortran/generated/sum_r8.c

## Purpose
Implements the `REAL(8)` libgfortran specialization of the Fortran `SUM` intrinsic. The generated file supplies `sum_r8`, `msum_r8`, and `ssum_r8` for the standard unmasked and masked runtime entry points.

## Important APIs/Data Structures
- Core types are `gfc_array_r8`, `GFC_REAL_8`, `gfc_array_l1`, and `index_type`.
- Rank/shape/stride handling uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `compile_options.bounds_check`, and `export_proto`.
- Generic iteration state is stored in `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control Flow
- `sum_r8` validates `pdim`, computes the output descriptor with one fewer rank, allocates storage if necessary, and reduces the chosen source dimension into one `GFC_REAL_8` value per destination element.
- `msum_r8` delegates to `sum_r8` on a null mask; otherwise it converts the mask descriptor to byte-oriented logical access and conditionally accumulates values where the mask is true.
- `ssum_r8` optimizes the scalar-mask case by forwarding to `sum_r8` for true/null masks or zero-filling the reduced-shape output for false masks.

## Dependencies
- Depends on `libgfortran.h` for descriptor macros, type definitions, allocation, bounds checking, and logical conversion.
- Compiled under `#if defined (HAVE_GFC_REAL_8) && defined (HAVE_GFC_REAL_8)`.
- A generator-emitted `HAVE_BACK_ARG` branch changes the plain-sum calling/loop shape.

## Integration Points
- Selected by gfortran lowering for `SUM` on `REAL(8)` arrays.
- Integrated with libgfortran descriptor allocation rules and runtime bounds checking.
- Masked entry points reflect frontend decisions about whether the mask is absent, scalar, or array-valued.

## Risks
- Accumulation uses `GFC_REAL_8` directly, so numerical error follows double-precision semantics with no compensating algorithm.
- Correctness depends on well-formed descriptors and mask/data shape agreement.
- The generated ABI variation around `HAVE_BACK_ARG` is a maintenance sensitivity.

## Test/Build Signals
- Generated runtime implementation with no local unit tests.
- Build support requires `HAVE_GFC_REAL_8` and the rest of libgfortran.
- Error paths are present for invalid dimensions, wrong return rank, unsupported logical widths, and bounds-check mismatches.
