# Research: sources/gcc/libgfortran/generated/product_c4.c

## Purpose
Implements generated libgfortran support for the `PRODUCT` intrinsic on `COMPLEX(4)` arrays. It provides unmasked, array-masked, and scalar-masked reduction helpers and is compiled only when `HAVE_GFC_COMPLEX_4` is available.

## Important APIs/Data Structures
The exported entry points are `product_c4`, `mproduct_c4`, and `sproduct_c4`, all centered on `gfc_array_c4` descriptors. Important data structures are the per-dimension extent/stride arrays, multidimensional counters, optional mask byte strides from `gfc_array_l1`, and a `GFC_COMPLEX_4` accumulator initialized to `1`.

## Control Flow
`product_c4` validates the 1-based `DIM`, rewrites it to zero-based indexing, computes the output descriptor shape by removing the reduced axis, optionally allocates `retarray`, and then multiplies one source slice per destination element. `mproduct_c4` performs the same outer traversal but only multiplies elements whose corresponding logical mask is true, while `sproduct_c4` returns the unmasked behavior for a true scalar mask and otherwise fills the destination with identity values.

## Dependencies
The file uses `libgfortran.h` for all descriptor introspection, allocation, mask-kind conversion, and runtime diagnostics. Bounds checking is controlled through `compile_options.bounds_check`, and optional `HAVE_BACK_ARG` generation affects the inner-loop shape.

## Integration Points
This source sits on the libgfortran side of compiler-lowered `PRODUCT` intrinsics for `COMPLEX(4)` arrays. The distinct exports for mask forms let generated code call directly into the matching runtime specialization.

## Risks
The generated carry loops across result coordinates are repetitive and error-prone if descriptor metadata is inconsistent. As a low-precision complex type, `COMPLEX(4)` is especially exposed to rounding accumulation and overflow during long products, and the implementation does not compensate numerically.

## Test/Build Signals
Runtime errors are present for bad dimensions, return-rank problems, illegal mask sizes, and bounds-check failures when enabled. There is no file-local self-test, so assurance comes from external intrinsic tests.
