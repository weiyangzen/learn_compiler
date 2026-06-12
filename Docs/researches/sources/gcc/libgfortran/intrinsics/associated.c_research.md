# Research: sources/gcc/libgfortran/intrinsics/associated.c

## Purpose
This file implements the `ASSOCIATED` intrinsic for array descriptors by checking whether a Fortran pointer and target describe the same live storage and shape.

## Important APIs/Data Structures
The exported function is `associated(const gfc_array_void *pointer, const gfc_array_void *target)`. It inspects descriptor fields through `GFC_DESCRIPTOR_DATA`, `GFC_DESCRIPTOR_SPAN`, `GFC_DESCRIPTOR_DTYPE`, `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, and `GFC_DESCRIPTOR_STRIDE`.

## Control Flow
The function first rejects null data pointers, mismatched base addresses, differing spans, differing types, and differing ranks. It then walks each dimension, requiring equal extents and matching strides except for extent-1 dimensions, and it rejects nonpositive extents. Only if all checks pass does it return true.

## Dependencies
The implementation depends only on `libgfortran.h` and the descriptor macro layer.

## Integration Points
It is used by the runtime side of Fortran pointer association semantics. Compiler-lowered code can call this helper once descriptors have been materialized.

## Risks
The function is intentionally strict and descriptor-based; it does not attempt alias analysis beyond exact descriptor equality. That means semantically related but differently described sections will not count as associated. The explicit rejection of nonpositive extents is also a policy choice worth preserving if descriptor semantics evolve.

## Test/Build Signals
Build coverage is straightforward. Runtime tests should exercise null pointers, identical targets, rank mismatches, extent-1 stride exceptions, and zero-sized descriptors.
