# Research: sources/gcc/libgfortran/generated/unpack_c4.c

## Purpose
Implements `UNPACK` for `COMPLEX(4)` arrays in libgfortran. It rebuilds an output array shaped like the logical `mask`, sourcing true positions from a linear `vector` and false positions from either a scalar fallback or an aligned field array.

## Important APIs/Data Structures
- Main types are `gfc_array_c4`, `GFC_COMPLEX_4`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Uses descriptor helpers `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime services are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Generic traversal uses `count`, `extent`, `rstride`, `fstride`, `mstride`, `rptr`, `fptr`, `mptr`, and `vptr`.

## Control Flow
- `unpack0_c4` preloads the scalar fallback value, normalizes the logical mask to `GFC_LOGICAL_1` addressing, allocates `ret` from the mask shape if needed, and then walks the output coordinate space. True mask entries copy from `vector`; false entries use the scalar fallback.
- `unpack1_c4` keeps the same control structure but reads false positions from `field` with descriptor-derived strides.
- The multidimensional loop advances with `count[]`, rewinding lower dimensions and ending by nulling `rptr`.

## Dependencies
- Depends on `libgfortran.h` for descriptor metadata, allocation, and mask conversion.
- Includes `<string.h>` as part of the generated template, even though the visible logic is pointer/descriptor based.
- Compilation is gated by `HAVE_GFC_COMPLEX_4`.

## Integration Points
- Used by gfortran lowering for `UNPACK` on `COMPLEX(4)` expressions.
- Assumes `vector` contains exactly the data needed for the true entries of `mask`.
- In the array-field variant, assumes the caller has already provided a conformable `field` descriptor.

## Risks
- No local validation protects against vector underflow/overflow relative to the number of true mask entries.
- No explicit bounds-check integration verifies `field` extents against `mask`.
- The generic stride logic is only as safe as the descriptors provided by the caller.

## Test/Build Signals
- Generated runtime source with no file-local tests.
- Buildability depends on `HAVE_GFC_COMPLEX_4` and the standard libgfortran runtime contracts.
- Runtime error handling explicitly covers unsupported logical storage sizes.
