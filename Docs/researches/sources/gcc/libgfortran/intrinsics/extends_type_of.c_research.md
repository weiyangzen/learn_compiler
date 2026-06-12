# Research: sources/gcc/libgfortran/intrinsics/extends_type_of.c

## Purpose
This file provides the runtime helper behind the Fortran 2003 `EXTENDS_TYPE_OF` intrinsic for polymorphic entities.

## Important APIs/Data Structures
It defines a local `vtype` structure containing a type hash, size, and `extends` link, and exports `is_extension_of(struct vtype *v1, struct vtype *v2)`.

## Control Flow
The function treats `NULL` specially to match unlimited-polymorphic unallocated/disassociated cases: null `v2` means success, null `v1` means failure. Otherwise it walks the `extends` chain from `v1` upward until it either finds `v2` or reaches the root.

## Dependencies
It depends only on `libgfortran.h` and the vtab layout agreement implied by the local `vtype` definition.

## Integration Points
Compiler lowering passes runtime type-table pointers rather than whole descriptors. This helper is therefore part of the polymorphism ABI between gfortran-generated code and libgfortran.

## Risks
The file assumes the passed vtab layout exactly matches the local `vtype` prefix. If the compiler and runtime ever diverge on that ABI, the walk becomes unsafe. The hash and size fields are currently unused here, so the function trusts pointer identity of type tables.

## Test/Build Signals
Tests should cover direct type equality, multi-level extension chains, null unlimited-polymorphic cases, and unrelated types.
