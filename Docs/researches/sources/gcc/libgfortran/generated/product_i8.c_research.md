# Research: sources/gcc/libgfortran/generated/product_i8.c

## Purpose
Implements generated libgfortran support for `PRODUCT` on unsigned 8-byte integer arrays, with both array-mask and scalar-mask variants. The file is compiled only when `HAVE_GFC_UINTEGER_8` is defined.

## Important APIs/Data Structures
The exported symbols are `product_i8`, `mproduct_i8`, and `sproduct_i8`, all based on `gfc_array_m8` descriptors and logical mask types. Important working structures are the per-dimension stride and extent arrays, counters for the retained dimensions, mask byte strides, and a `GFC_UINTEGER_8` accumulator seeded with `1`.

## Control Flow
The unmasked routine reduces one dimension by iterating over every retained coordinate and multiplying across the selected axis. The array-mask routine mirrors that traversal with a logical descriptor in step, and the scalar-mask routine either forwards to the unmasked version or populates the result with identity values when masking disables the reduction.

## Dependencies
`libgfortran.h` supplies descriptor access, allocation, runtime error reporting, bounds checking, and logical normalization. Generated compile-time branches around `HAVE_BACK_ARG` and optional logical-16 support influence some emitted code.

## Integration Points
This file is one kind-specialized member of libgfortran's descriptor-based `PRODUCT` runtime. Compiler-lowered Fortran calls bind directly to these symbols based on element kind and mask form.

## Risks
Unsigned multiplication wraps modulo `2^64`, so overflow is silent and intentional. The code also assumes descriptor shapes and strides are coherent across source, destination, and mask arrays, with only partial checking available under bounds-check mode.

## Test/Build Signals
There are runtime diagnostics for bad dimensions, return-rank issues, strange mask sizes, and optional extent mismatches. No file-local tests exist, so regression confidence comes from external libgfortran tests.
