# Research: sources/gcc/libgfortran/generated/unpack_i2.c

## Purpose
Implements `UNPACK` for `INTEGER(2)` arrays in libgfortran. The result shape follows the logical mask, with true positions sourced from a linear vector and false positions sourced from either a scalar or array field.

## Important APIs/Data Structures
- Uses `gfc_array_i2`, `GFC_INTEGER_2`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Descriptor operations use `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Traversal state is kept in `count`, `extent`, `rstride`, `fstride`, `mstride`, and `vstride0`.

## Control Flow
- `unpack0_i2` validates and byte-normalizes the mask kind, allocates the return array if needed, and then walks the output space. Each true mask consumes the next vector element, while each false mask writes the scalar fallback value.
- `unpack1_i2` performs the same multidimensional traversal but uses the `field` array for false positions.
- The loop treats zero strides as one so contiguous and scalar-like descriptors share the same path.

## Dependencies
- Built on `libgfortran.h` for descriptors, runtime allocation, and logical conversion.
- Includes `<string.h>` as part of the generated source template.
- Compilation is gated by `HAVE_GFC_INTEGER_2`.

## Integration Points
- Selected by compiler lowering for `UNPACK` on `INTEGER(2)` values.
- Assumes the frontend/runtime have already established the correct vector length and field conformance.
- Return descriptor allocation is derived from the mask descriptor, coupling this file to the standard libgfortran array ABI.

## Risks
- Missing local validation of vector length versus true-mask count can expose memory-safety issues if callers violate the contract.
- No explicit bounds-check path verifies field and mask shape agreement.
- Descriptor corruption would directly affect pointer arithmetic.

## Test/Build Signals
- Generated runtime source with no local tests.
- Buildability depends on `HAVE_GFC_INTEGER_2` and the usual libgfortran runtime support.
- Explicit diagnostics are mainly limited to unsupported logical storage widths.
