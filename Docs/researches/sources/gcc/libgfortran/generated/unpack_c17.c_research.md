# Research: sources/gcc/libgfortran/generated/unpack_c17.c

## Purpose
Implements the libgfortran `UNPACK` specialization for `COMPLEX(17)` arrays. The file provides scalar-field (`unpack0_c17`) and array-field (`unpack1_c17`) reconstruction paths.

## Important APIs/Data Structures
- Uses `gfc_array_c17`, `GFC_COMPLEX_17`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Descriptor operations use `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- `count`, `extent`, `rstride`, `fstride`, `mstride`, and `vstride0` represent the multidimensional traversal state.

## Control Flow
- `unpack0_c17` loads a constant fallback complex value, normalizes mask storage to byte-oriented logical access, allocates the return array from the mask descriptor when necessary, and iterates through the output shape. True mask elements consume `vector` sequentially; false mask elements use the constant fallback.
- `unpack1_c17` keeps the same output/mask/vector traversal but reads false positions from the `field` array using its descriptor strides.
- Scalar-like zero strides are normalized to one so the same loop can handle a range of descriptor layouts.

## Dependencies
- Built on `libgfortran.h` for descriptors, runtime allocation, and mask conversion.
- Includes `<string.h>` through the generated template.
- Compiles only when `HAVE_GFC_COMPLEX_17` is defined.

## Integration Points
- Called from frontend-lowered `UNPACK` operations over `COMPLEX(17)` values.
- Relies on higher-level caller guarantees for vector length and field conformance.
- Shares the logical-descriptor normalization path used across the generated `UNPACK` specializations.

## Risks
- Missing local checks for vector exhaustion and field/mask shape equality leave correctness dependent on caller contracts.
- Unsupported logical element sizes cause immediate runtime failure.
- Descriptor corruption would directly affect pointer advancement and result placement.

## Test/Build Signals
- Generated runtime implementation with no local test code.
- Build support depends on `HAVE_GFC_COMPLEX_17` and the rest of libgfortran.
- In-file diagnostics are limited mainly to logical-mask size validation.
