# Research: sources/gcc/libgfortran/generated/unpack_i4.c

## Purpose
Implements the `UNPACK` intrinsic specialization for `INTEGER(4)` arrays. It rebuilds an output array with the mask's shape, reading true positions from the vector and false positions from either a scalar or array field source.

## Important APIs/Data Structures
- Core types are `gfc_array_i4`, `GFC_INTEGER_4`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime support comes from `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Multidimensional traversal is represented by `count`, `extent`, `rstride`, `fstride`, `mstride`, and `vstride0`.

## Control Flow
- `unpack0_i4` normalizes the logical mask descriptor, allocates `ret` from the mask shape when needed, and walks the result. True mask entries consume the next vector element; false entries use the scalar fallback value.
- `unpack1_i4` reuses the same traversal skeleton but reads false entries from the `field` array with descriptor-derived strides.
- Empty result extents short-circuit the routine before entering the loop.

## Dependencies
- Depends on `libgfortran.h` for descriptor metadata, memory allocation, and logical conversion.
- Includes `<string.h>` via the generated template.
- Compiles only when `HAVE_GFC_INTEGER_4` is available.

## Integration Points
- Used by gfortran lowering of `UNPACK` for four-byte integers.
- Relies on caller-side guarantees that vector length matches the number of true mask elements.
- Array-field traversal assumes `field` is conformable to the mask shape/order.

## Risks
- No local check validates vector exhaustion or field-shape agreement.
- Unsupported logical mask widths raise `runtime_error`.
- Descriptor inconsistencies would compromise the generic pointer/stride traversal.

## Test/Build Signals
- Generated runtime implementation without file-local tests.
- Build support depends on `HAVE_GFC_INTEGER_4` and the libgfortran runtime layer.
- In-file diagnostics are limited and mostly focused on logical kind validation.
