# Research: sources/gcc/libgfortran/generated/unpack_i16.c

## Purpose
Implements the `UNPACK` specialization for `INTEGER(16)` arrays. It reconstructs the result array in mask order, taking true entries from the vector and false entries from either a scalar field or an array field.

## Important APIs/Data Structures
- Uses `gfc_array_i16`, `GFC_INTEGER_16`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Descriptor helpers are `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime support comes from `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Loop state is represented by `count`, `extent`, `rstride`, `fstride`, `mstride`, and `vstride0`.

## Control Flow
- `unpack0_i16` loads the scalar fallback value, normalizes mask storage to byte-addressed logicals, optionally allocates `ret` from mask metadata, and writes each output element by choosing between the next vector value and the scalar fallback.
- `unpack1_i16` keeps the same traversal but sources false positions from the aligned `field` array.
- The functions normalize zero strides to one so a single traversal implementation can handle multiple descriptor layouts.

## Dependencies
- Depends on `libgfortran.h` for descriptor metadata, allocation, and logical conversion.
- Includes `<string.h>` through the common generated template.
- Compiled only when `HAVE_GFC_INTEGER_16` is defined.

## Integration Points
- Used by frontend-lowered `UNPACK` expressions for `INTEGER(16)`.
- The return descriptor is derived from the mask descriptor when the caller passes an unallocated result.
- Vector length and field conformance are assumed to be enforced outside this file.

## Risks
- No explicit local check prevents vector underrun/overrun if the number of true mask entries is wrong.
- The array-field path trusts the caller to provide a shape-compatible `field`.
- Unsupported logical widths cause runtime failure; malformed descriptors can still misdirect traversal.

## Test/Build Signals
- Generated C source without a local test harness.
- Build support depends on `HAVE_GFC_INTEGER_16` and libgfortran runtime services.
- In-file diagnostics are focused on logical-mask size validation rather than full semantic conformance.
