# Research: sources/gcc/libgfortran/generated/unpack_i1.c

## Purpose
Implements `UNPACK` for `INTEGER(1)` arrays in libgfortran. The file rebuilds an array with the mask's shape from a linear source vector, using either a scalar fallback (`unpack0_i1`) or an array fallback (`unpack1_i1`) where the mask is false.

## Important APIs/Data Structures
- Core types are `gfc_array_i1`, `GFC_INTEGER_1`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Traversal state lives in `count`, `extent`, `rstride`, `fstride`, `mstride`, `rptr`, `fptr`, `mptr`, and `vptr`.

## Control Flow
- `unpack0_i1` converts the mask descriptor into byte-oriented logical access, allocates the result from the mask descriptor when needed, and iterates through every output coordinate. True mask entries consume `vector` linearly; false entries write the constant fallback value.
- `unpack1_i1` uses the same mask/result/vector traversal but reads false positions from the `field` array with descriptor-driven strides.
- Empty extents short-circuit the function before traversal begins.

## Dependencies
- Depends on `libgfortran.h` for descriptors, allocation, and logical conversion.
- Includes `<string.h>` in the generated template.
- Compilation is gated by `HAVE_GFC_INTEGER_1`.

## Integration Points
- Invoked by gfortran lowering of `UNPACK` for one-byte integers.
- Expects the caller/frontend to ensure vector length equals the number of true mask entries.
- In the array-field path, assumes `field` is conformable to the mask traversal.

## Risks
- No local check validates vector consumption against the true-mask count.
- No explicit runtime bounds-check path verifies `field` shape compatibility.
- Incorrect descriptors can break pointer arithmetic despite the generic loop structure.

## Test/Build Signals
- Generated runtime source with no file-local tests.
- Build viability depends on `HAVE_GFC_INTEGER_1` and the surrounding libgfortran runtime support.
- Runtime errors are explicit for unsupported logical sizes but not for higher-level conformance mistakes.
