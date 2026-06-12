# Research: sources/gcc/libgfortran/generated/product_r17.c

## Purpose
Implements generated libgfortran support for the `PRODUCT` intrinsic on `REAL(17)` arrays, with unmasked, array-masked, and scalar-masked reductions. It is only available when `HAVE_GFC_REAL_17` is defined.

## Important APIs/Data Structures
The file exports `product_r17`, `mproduct_r17`, and `sproduct_r17`, all built around `gfc_array_r17` descriptors. Working data includes per-dimension extents and strides, multidimensional counters, mask byte strides, and a `GFC_REAL_17` accumulator initialized to `1`.

## Control Flow
`product_r17` validates the user dimension, shapes the return descriptor to rank minus one, allocates or checks the destination, and then computes one reduced product per destination element. `mproduct_r17` performs the same outer loop with synchronized mask traversal, and `sproduct_r17` either delegates to the base function or emits identity values everywhere when a false scalar mask suppresses all source contributions.

## Dependencies
The implementation depends on `libgfortran.h` for descriptor accessors, allocation, runtime diagnostics, bounds checking, and logical-kind conversion. Compile-time branches around optional back arguments and logical-16 support are generated into the file.

## Integration Points
This source is one member of libgfortran's generated runtime surface for array intrinsics and is called directly by compiler-lowered `PRODUCT` operations on `REAL(17)` arrays. The separate entry points match the front end's chosen mask representation.

## Risks
Floating-point reduction order is serial and may not match numerically stable alternatives. The file also assumes coherent descriptor metadata and synchronized source/mask extents, with some invariants only checked when bounds checking is enabled.

## Test/Build Signals
Runtime error paths exist for invalid dimensions, return-rank mismatches, malformed logical kinds, and optional shape mismatches. There are no embedded unit tests in the source.
