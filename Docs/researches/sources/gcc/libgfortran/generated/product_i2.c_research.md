# Research: sources/gcc/libgfortran/generated/product_i2.c

## Purpose
Implements generated libgfortran support for the `PRODUCT` intrinsic on unsigned 2-byte integer arrays, including masked variants. The file is conditionally compiled when `HAVE_GFC_UINTEGER_2` is defined.

## Important APIs/Data Structures
The file exports `product_i2`, `mproduct_i2`, and `sproduct_i2`, all using `gfc_array_m2` descriptors together with array or scalar logical masks. Shared state includes descriptor-derived extents and strides, multidimensional counters, and a `GFC_UINTEGER_2` result accumulator initialized to `1`.

## Control Flow
`product_i2` reduces one chosen dimension at a time by iterating over all coordinates in the remaining rank and multiplying the source slice for each destination element. `mproduct_i2` uses an additional mask iterator in byte strides so only true mask elements participate, and `sproduct_i2` falls back to the base implementation for a true scalar mask or writes identity values when the mask is false.

## Dependencies
The implementation relies on `libgfortran.h` for descriptor inspection macros, allocation, runtime errors, bounds checks, and logical-kind normalization. Optional generated branches depend on `HAVE_BACK_ARG` and `HAVE_GFC_LOGICAL_16`.

## Integration Points
This helper set plugs into libgfortran's descriptor-driven intrinsic runtime and is selected by compiler lowering for unsigned 2-byte `PRODUCT` operations. Direct symbol names encode both the intrinsic and the element kind.

## Risks
Unsigned products wrap on overflow, matching the underlying element type rather than mathematical integer semantics. The hand-managed multidimensional traversal assumes coherent source, result, and mask descriptors; subtle generator or descriptor bugs would be hard to diagnose from this code alone.

## Test/Build Signals
Runtime diagnostics exist for invalid `DIM`, return-shape mismatches, funny logical sizes, and optional bounds-check failures. The file itself contains no tests, so verification must come from the wider runtime test suite.
