# Research: sources/gcc/libgfortran/generated/unpack_i8.c

## Purpose
Implements `UNPACK` for `INTEGER(8)` arrays in libgfortran. The generated code rebuilds an output array shaped like `mask`, selecting elements from `vector` for true mask entries and from either a scalar or array field for false entries.

## Important APIs/Data Structures
- Uses `gfc_array_i8`, `GFC_INTEGER_8`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Descriptor helpers include `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Loop bookkeeping uses `count`, `extent`, `rstride`, `fstride`, `mstride`, and `vstride0`.

## Control Flow
- `unpack0_i8` loads the scalar fallback, converts the logical descriptor to byte-addressable form, allocates the return array from mask metadata if needed, and emits one result element per mask position by choosing between `vector` and the scalar fallback.
- `unpack1_i8` keeps the same control structure but pulls false positions from the `field` array.
- Zero stride normalization keeps the loop generic across scalar-like and contiguous descriptors.

## Dependencies
- Built on `libgfortran.h` for descriptors, allocation, and logical conversion.
- Includes `<string.h>` as a generated-template dependency.
- Compiles only when `HAVE_GFC_INTEGER_8` is defined.

## Integration Points
- Invoked by compiler-generated `UNPACK` code for `INTEGER(8)`.
- Shares the standard libgfortran convention that an unallocated return descriptor should be populated from mask metadata.
- Assumes higher layers have already validated vector length and field conformance.

## Risks
- There is no local verification that the vector length matches the number of true mask entries.
- The array-field path assumes `field` has compatible extents and traversal order.
- Bad descriptor metadata can break traversal despite the simple control structure.

## Test/Build Signals
- Generated runtime source with no file-local tests.
- Build viability depends on `HAVE_GFC_INTEGER_8` and the usual libgfortran runtime environment.
- Runtime errors are explicit for unsupported logical widths but not for all semantic mismatches.
