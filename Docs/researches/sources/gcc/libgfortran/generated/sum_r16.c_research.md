# Research: sources/gcc/libgfortran/generated/sum_r16.c

## Purpose
Implements the `REAL(16)` specialization of the Fortran `SUM` intrinsic in libgfortran, using `gfc_array_r16` / `GFC_REAL_16`. The file provides `sum_r16`, `msum_r16`, and `ssum_r16`.

## Important APIs/Data Structures
- Uses `gfc_array_r16`, `GFC_REAL_16`, `gfc_array_l1`, and `index_type`.
- Descriptor interaction uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `compile_options.bounds_check`, and `export_proto`.
- The generalized nested-loop state lives in `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control Flow
- `sum_r16` validates the requested dimension, prepares or checks the return descriptor, and reduces the source array along the chosen axis into one destination element per remaining coordinate.
- `msum_r16` handles the array-mask case by normalizing the logical descriptor to `GFC_LOGICAL_1` addressing and skipping source elements where the mask is false.
- `ssum_r16` handles the scalar-mask case by either reusing the plain reducer or generating an all-zero destination when the scalar mask is false.

## Dependencies
- Depends on `libgfortran.h` for type definitions, descriptor macros, allocation, bounds checking, and logical conversion.
- Compiled only under `#if defined (HAVE_GFC_REAL_16) && defined (HAVE_GFC_REAL_16)`.
- Includes a generated `HAVE_BACK_ARG` split around the plain reduction implementation.

## Integration Points
- Called from compiler-generated `SUM` lowering for `REAL(16)` arrays.
- Works with the runtime convention that an unallocated result descriptor should be populated and allocated by the intrinsic implementation.
- Shares the common libgfortran bounds-check infrastructure with other intrinsic helpers.

## Risks
- No widened accumulator is used beyond `GFC_REAL_16`; floating-point behavior follows the target type directly.
- Mismatched array or mask descriptors can still compromise traversal if they escape the explicit checks.
- The array-mask path assumes source and mask extents match when bounds checking is enabled.

## Test/Build Signals
- Generated C file with no self-contained tests.
- Build support depends on `HAVE_GFC_REAL_16` plus the normal runtime headers and helpers.
- Runtime diagnostics cover invalid dimensions, return-rank mismatches, unsupported logical kinds, and checked extent mismatches.
