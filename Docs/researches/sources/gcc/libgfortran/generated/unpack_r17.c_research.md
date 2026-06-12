# Research: sources/gcc/libgfortran/generated/unpack_r17.c

## Purpose
Implements the libgfortran `UNPACK` specialization for `REAL(17)` arrays. It reconstructs a mask-shaped result array by consuming a linear vector for true mask positions and either a scalar or array fallback for false positions.

## Important APIs/Data Structures
- Uses `gfc_array_r17`, `GFC_REAL_17`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Descriptor support comes from `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Multidimensional traversal state is stored in `count`, `extent`, `rstride`, `fstride`, `mstride`, and `vstride0`.

## Control Flow
- `unpack0_r17` normalizes the mask descriptor, allocates the return array from mask shape if necessary, and then writes the output in mask order. True entries advance through `vector`; false entries write the scalar fallback.
- `unpack1_r17` uses the same loop skeleton but reads false positions from the aligned `field` descriptor.
- Zero strides are normalized to one, and empty extents short-circuit before the loop begins.

## Dependencies
- Built on `libgfortran.h` for descriptors, allocation, and logical conversion.
- Includes `<string.h>` through the common generated template.
- Compiles only when `HAVE_GFC_REAL_17` is defined.

## Integration Points
- Used by compiler lowering of `UNPACK` for this extended real kind.
- Expects the caller to provide a vector whose element count matches the number of true mask entries.
- The array-field variant assumes the `field` descriptor is conformable to the mask shape/order.

## Risks
- There is no local check for vector exhaustion or field conformance.
- Unsupported logical element widths raise `runtime_error`.
- Descriptor corruption would directly affect pointer arithmetic and array reconstruction.

## Test/Build Signals
- Generated C runtime source with no local test harness.
- Buildability depends on `HAVE_GFC_REAL_17` and the surrounding libgfortran runtime layer.
- In-file error handling is narrow and mostly limited to logical-mask representation checks.
