# Research: sources/gcc/libgfortran/generated/product_c8.c

## Purpose
Implements generated libgfortran support for `PRODUCT` on `COMPLEX(8)` arrays, including masked variants. The translation unit is only built when `HAVE_GFC_COMPLEX_8` is available.

## Important APIs/Data Structures
The public entry points are `product_c8`, `mproduct_c8`, and `sproduct_c8`, using `gfc_array_c8` descriptors, `index_type` dimensions, `gfc_array_l1` array masks, and `GFC_LOGICAL_4` scalar masks. The implementation depends on descriptor-derived extents and strides plus a `GFC_COMPLEX_8` accumulator initialized to `1`.

## Control Flow
The unmasked routine validates `DIM`, creates or validates the return descriptor shape, and walks all retained coordinates while reducing the removed axis. The array-mask variant keeps source and mask iterators in sync so only true mask elements contribute to the product, and the scalar-mask variant either defers to the base implementation or writes identity values across the entire result.

## Dependencies
All descriptor operations, allocation helpers, runtime errors, bounds checks, and logical-kind normalization are imported from `libgfortran.h`. Conditional code generation for `HAVE_BACK_ARG` and optional logical-16 support shapes some branches.

## Integration Points
This file is a generated piece of the array intrinsic runtime used by compiler lowering of `PRODUCT` on `COMPLEX(8)` arrays. The three exported symbols correspond directly to how the front end classifies the `MASK` argument form.

## Risks
The code assumes descriptor and mask metadata are coherent and does not defend against aliasing or malformed stride information beyond basic bounds checks. Numerical behavior is a straightforward multiplication chain, so complex overflow and NaN propagation remain fully target-dependent.

## Test/Build Signals
The file contains runtime error messages for invalid dimensions, rank mismatches, funny logical sizes, and optional extent checks. No standalone tests are embedded here; validation is external.
