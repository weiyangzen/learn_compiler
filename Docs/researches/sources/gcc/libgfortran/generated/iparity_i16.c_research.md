# Research: sources/gcc/libgfortran/generated/iparity_i16.c
## Purpose
This generated runtime file implements the Fortran `IPARITY` reduction for `INTEGER(16)` arrays, including unmasked, array-masked, and scalar-masked entry points.

## Important APIs/data structures
The file works with `gfc_array_i16` descriptors for source and result arrays and `gfc_array_l1` for array masks. It uses `index_type` arrays to hold counters, extents, source strides, destination strides, and mask strides. Key helpers are `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`.

## Control flow
`iparity_i16` checks the requested reduction dimension, computes the reduced result shape, allocates `retarray` if needed, and then iterates through all non-reduced coordinates using an odometer loop. For each slice it XOR-reduces all `INTEGER(16)` elements along the chosen dimension, producing zero for empty reductions. `miparity_i16` follows the same traversal but also normalizes the logical mask kind and only folds in elements whose mask entries are true. `siparity_i16` reuses `iparity_i16` when the scalar mask is absent or true, and otherwise allocates or validates the result shape and writes zeros everywhere.

## Dependencies
The file includes `libgfortran.h` and is enabled when `HAVE_GFC_INTEGER_16` is defined, with the guard redundantly checking the same macro twice. Conditional compilation also references `HAVE_BACK_ARG` and optionally `HAVE_GFC_LOGICAL_16`.

## Integration points
This is the runtime backend for compiler-generated `IPARITY` calls on 16-byte integers. It integrates with libgfortran’s descriptor ABI, runtime allocation model, and bounds-checking support.

## Risks
Descriptor integrity is critical: wrong ranks, extents, or strides can trigger runtime errors or bad traversals. Mask-kind reinterpretation depends on byte-stride arithmetic and `GFOR_POINTER_TO_L1`, so a corrupted mask descriptor would miscompute parity. The scalar-false fast path bypasses the source array entirely and returns a zero-filled reduced result.

## Test/build signals
There are no direct tests in the file. Build participation depends on `HAVE_GFC_INTEGER_16`, and runtime error messages identify the intrinsic as `IPARITY` when checks fail.
