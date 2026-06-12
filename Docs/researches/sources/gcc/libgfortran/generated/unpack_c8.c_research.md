# Research: sources/gcc/libgfortran/generated/unpack_c8.c

## Purpose
Implements the `UNPACK` intrinsic specialization for `COMPLEX(8)` arrays. It reconstructs an array shaped like `mask` using the linear `vector` for true mask positions and either a scalar or array `field` source for false positions.

## Important APIs/Data Structures
- Uses `gfc_array_c8`, `GFC_COMPLEX_8`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Descriptor support comes from `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Traversal state includes `count`, `extent`, `rstride`, `fstride`, `mstride`, and `vstride0`.

## Control Flow
- `unpack0_c8` loads the scalar fallback, validates and normalizes the logical mask kind, allocates the return descriptor from mask metadata when required, and then walks the result array. A true mask consumes one `vector` element; a false mask writes `fval`.
- `unpack1_c8` follows the same loop nest but reads false positions from the `field` array using `fptr` and `fstride`.
- Zero strides are normalized to one so contiguous and scalar-like descriptors can share the same traversal logic.

## Dependencies
- Relies on `libgfortran.h` for descriptors, allocation, and logical conversion helpers.
- Includes `<string.h>` through the generated template.
- Compiled only when `HAVE_GFC_COMPLEX_8` is available.

## Integration Points
- Used by the frontend/runtime lowering of `UNPACK` for `COMPLEX(8)` values.
- Assumes the vector length matches the number of true mask entries.
- Assumes array-field descriptors are traversable with the same shape order as the mask.

## Risks
- The file does not locally enforce vector-length or field-shape invariants.
- Unsupported logical sizes fail via `runtime_error`.
- Bad descriptor strides or extents would corrupt iteration order and memory access.

## Test/Build Signals
- Generated C runtime source with no local tests.
- Build support depends on `HAVE_GFC_COMPLEX_8` and the libgfortran runtime environment.
- In-file diagnostics are narrow and mostly limited to logical-mask representation validation.
