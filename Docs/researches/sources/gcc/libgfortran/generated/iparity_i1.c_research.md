# Research: sources/gcc/libgfortran/generated/iparity_i1.c
## Purpose
This generated runtime file implements the Fortran `IPARITY` reduction for `INTEGER(1)` arrays. It exposes the plain reduction (`iparity_i1`), array-mask variant (`miparity_i1`), and scalar-mask variant (`siparity_i1`).

## Important APIs/data structures
The main descriptors are `gfc_array_i1` for source and result arrays and `gfc_array_l1` for array masks. Iteration state uses `index_type` arrays for `count`, `extent`, `sstride`, `dstride`, and `mstride`. Descriptor and runtime services include `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, and `GFOR_POINTER_TO_L1`.

## Control flow
`iparity_i1` validates `DIM`, computes the reduction-axis extent and stride, lowers the result rank by removing that axis, and allocates or validates the result descriptor. It then traverses all remaining coordinates with an odometer loop and reduces each slice using bitwise XOR, returning zero when the reduction length is non-positive. `miparity_i1` adds logical-mask normalization by size and advances a parallel mask cursor so only true elements participate in the XOR. `siparity_i1` dispatches to the unmasked routine when the scalar mask is absent or true; otherwise it allocates or validates the reduced result descriptor and fills every result element with zero.

## Dependencies
The file includes `libgfortran.h` and is compiled only when `HAVE_GFC_INTEGER_1` is defined, although the preprocessor guard repeats the same macro twice. Conditional code also references `HAVE_BACK_ARG` and optionally `HAVE_GFC_LOGICAL_16`.

## Integration points
This file is part of libgfortran’s intrinsic runtime surface for compiler-lowered `IPARITY` calls on 1-byte integers. It integrates with descriptor-based calling conventions, runtime allocation, and optional bounds-check instrumentation.

## Risks
Invalid `DIM`, mismatched result rank/extents, or incompatible mask extents cause runtime errors, especially when bounds checking is enabled. Mask handling depends on converting arbitrary logical kinds into byte-addressed `GFC_LOGICAL_1` access, so corrupt mask descriptors would skew results. The scalar-false path intentionally zero-fills the reduced result without reading the source array.

## Test/build signals
There are no local tests in the source. Build visibility depends on `HAVE_GFC_INTEGER_1`, and runtime diagnostics mention `IPARITY`, providing an observable signal when descriptor metadata is invalid.
