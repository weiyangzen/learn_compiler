# Research: sources/gcc/libgfortran/generated/unpack_c16.c

## Purpose
Implements `UNPACK` for `COMPLEX(16)` in libgfortran. It rebuilds an array with the mask's shape by taking true positions from the linear `vector` and false positions from either a scalar field (`unpack0_c16`) or an array field (`unpack1_c16`).

## Important APIs/Data Structures
- Core types are `gfc_array_c16`, `GFC_COMPLEX_16`, `gfc_array_l1`, `GFC_LOGICAL_1`, and `index_type`.
- Uses `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, and `GFC_DIMENSION_SET`.
- Runtime helpers are `xmallocarray`, `runtime_error`, and `GFOR_POINTER_TO_L1`.
- Loop state is held in `count`, `extent`, `rstride`, `fstride`, `mstride`, plus `vstride0`.

## Control Flow
- `unpack0_c16` converts the logical mask descriptor into byte-addressable form, allocates the return descriptor from the mask shape if `ret->base_addr == NULL`, and iterates across the result. True mask entries copy from `vector`; false entries write the preloaded scalar `fval`.
- `unpack1_c16` uses the same traversal but reads false positions from the `field` array through `fptr` and `fstride`.
- The outer loop advances multidimensionally through `count[]`, resetting lower dimensions when their extents are exhausted.

## Dependencies
- Depends on `libgfortran.h` for runtime descriptors, memory allocation, and logical conversion.
- Includes `<string.h>` as part of the generated template.
- Compilation is gated by `HAVE_GFC_COMPLEX_16`.

## Integration Points
- Targeted by compiler lowering of `UNPACK` for `COMPLEX(16)` expressions.
- Expects the caller to pass a vector long enough to supply all true mask entries.
- In `unpack1_c16`, `field` is assumed to have the same effective shape traversal as `mask`.

## Risks
- No local guard checks that the number of true mask entries matches the vector length.
- No explicit bounds-check path verifies `field` conformance against `mask`.
- Incorrect descriptor strides or extents would break the generic traversal.

## Test/Build Signals
- Generated C source with no file-local tests.
- Buildability depends on `HAVE_GFC_COMPLEX_16` and libgfortran runtime support.
- Runtime errors are explicit for unsupported logical mask sizes; most other correctness requirements are contractual.
