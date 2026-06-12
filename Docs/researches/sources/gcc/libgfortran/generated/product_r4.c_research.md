# Research: sources/gcc/libgfortran/generated/product_r4.c

## Purpose
Implements generated libgfortran support for `PRODUCT` on `REAL(4)` arrays, including both forms of `MASK`. The translation unit is active only when `HAVE_GFC_REAL_4` is available.

## Important APIs/Data Structures
The exported symbols are `product_r4`, `mproduct_r4`, and `sproduct_r4`, using `gfc_array_r4` descriptors, `index_type` dimensions, and logical mask inputs. Descriptor-derived extents, source/destination strides, mask byte strides, and a `GFC_REAL_4` accumulator initialized to `1` are the main data structures.

## Control Flow
The unmasked function reduces one selected dimension by traversing all remaining coordinates and multiplying the corresponding source line. The array-mask variant filters each source element through a synchronized logical descriptor, while the scalar-mask variant either reuses the unmasked path or fills the return array with ones when the mask is false.

## Dependencies
All descriptor operations, allocation, runtime diagnostics, and bounds helpers come from `libgfortran.h`. The generated code also carries compile-time conditionals for optional back arguments and larger logical kinds.

## Integration Points
This file sits under libgfortran's descriptor runtime and is used by compiler-generated calls for `REAL(4)` `PRODUCT` expressions. Separate exports correspond to absent, array, and scalar mask lowering cases.

## Risks
Because `REAL(4)` has limited precision, long products are exposed to rounding loss and overflow quickly. The generated iterator logic is repetitive and depends on descriptor correctness, which can make latent shape or stride bugs difficult to isolate.

## Test/Build Signals
The implementation reports invalid dimensions, return-rank mismatches, illegal mask sizes, and optional bounds-check failures at runtime. No local test code is present.
