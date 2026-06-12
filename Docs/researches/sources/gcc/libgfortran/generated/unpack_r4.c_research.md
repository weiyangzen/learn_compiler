# Research: sources/gcc/libgfortran/generated/unpack_r4.c

## Purpose
Implements the `UNPACK` specialization for `REAL(4)` arrays. It reconstructs an array shaped like `mask`, taking true positions from a linear vector and false positions from either a scalar fallback or an aligned field array.

## Important APIs/Data Structures
- Core types are `gfc_array_r4`, `GFC_REAL_4`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Traversal bookkeeping is stored in `count`, `extent`, `rstride`, `fstride`, `mstride`, and `vstride0`.

## Control Flow
- `unpack0_r4` validates and normalizes the logical mask kind, allocates `ret` from the mask descriptor when needed, and iterates through the result in mask order. True mask entries copy from `vector`; false entries write the scalar fallback value.
- `unpack1_r4` reuses the same multidimensional traversal but reads false positions from the `field` array using descriptor-derived strides.
- The functions normalize zero strides to one for return, mask, vector, and field access to keep one generic loop body.

## Dependencies
- Depends on `libgfortran.h` for descriptors, allocation, and logical conversion.
- Includes `<string.h>` as a generated-template dependency.
- Compiles only when `HAVE_GFC_REAL_4` is available.

## Integration Points
- Used by gfortran lowering for `UNPACK` on `REAL(4)` values.
- Assumes the vector contains enough elements for the true entries of `mask`.
- Assumes the array field, when present, is conformable to the mask traversal.

## Risks
- There is no local validation that vector length matches true-mask count.
- No explicit bounds-check path verifies field extents against the mask.
- Descriptor inconsistencies would break the pointer-based traversal logic.

## Test/Build Signals
- Generated runtime implementation with no file-local tests.
- Build support depends on `HAVE_GFC_REAL_4` and the standard libgfortran runtime support.
- Explicit diagnostics are mostly limited to unsupported logical-mask sizes.
