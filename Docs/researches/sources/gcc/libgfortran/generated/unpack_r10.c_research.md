# Research: sources/gcc/libgfortran/generated/unpack_r10.c

## Purpose
Implements the `UNPACK` intrinsic specialization for `REAL(10)` arrays. It reconstructs a mask-shaped result from a linear vector, using either a scalar fallback value or an array-valued fallback for positions where the mask is false.

## Important APIs/Data Structures
- Uses `gfc_array_r10`, `GFC_REAL_10`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Descriptor operations use `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Traversal bookkeeping uses `count`, `extent`, `rstride`, `fstride`, `mstride`, and `vstride0`.

## Control Flow
- `unpack0_r10` validates and normalizes the logical mask kind, allocates the return descriptor from the mask when necessary, and iterates through the output. True mask entries copy the next vector element; false entries write the preloaded scalar fallback.
- `unpack1_r10` keeps the same mask/result/vector traversal but takes false entries from the `field` array using its descriptor strides.
- Empty extents and zero strides are handled uniformly so the same loop works across descriptor layouts.

## Dependencies
- Depends on `libgfortran.h` for array descriptors, allocation, and logical conversion helpers.
- Includes `<string.h>` via the generated template.
- Compiled only under `HAVE_GFC_REAL_10`.

## Integration Points
- Used by gfortran lowering of `UNPACK` for `REAL(10)` data.
- Assumes the vector length matches the number of true mask entries.
- Assumes array fields are shape-compatible with the mask traversal.

## Risks
- No local enforcement exists for vector length or field/mask conformance.
- Unsupported logical widths terminate via `runtime_error`.
- Descriptor inconsistency would directly affect pointer arithmetic and output placement.

## Test/Build Signals
- Generated runtime source with no local tests.
- Buildability depends on `HAVE_GFC_REAL_10` plus the surrounding libgfortran runtime layer.
- In-file diagnostics are limited mainly to logical mask representation validation.
