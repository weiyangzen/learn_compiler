# Research: sources/gcc/libgfortran/intrinsics/move_alloc.c

## Purpose
This file implements the generic `MOVE_ALLOC` intrinsic by transferring allocation ownership from one descriptor to another without copying data.

## Important APIs/Data Structures
The exports are `move_alloc(gfc_array_char *from, gfc_array_char *to)` and `move_alloc_c`, the latter being a character-length wrapper. The function mutates descriptor bounds, strides, dtype, offset, and base pointer fields directly.

## Control Flow
The routine first frees any existing storage owned by `to`. It then copies each dimension’s bounds and stride from `from` to `to`, while collapsing each `from` dimension to a zero-stride self-bound state. Finally it copies the dtype and offset, transfers `base_addr`, and nulls out `from->base_addr`.

## Dependencies
It depends on `libgfortran.h`, descriptor macros like `GFC_DIMENSION_SET`, and `free`.

## Integration Points
This file is the runtime half of `MOVE_ALLOC` semantics. It assumes shape/type compatibility has already been enforced by the compiler or caller.

## Risks
The implementation directly frees `to->base_addr` before moving, so misuse with aliasing descriptors could double-free or invalidate shared storage. It also only nulls the moved-from base pointer; descriptor metadata remains partially populated and must be interpreted consistently by the rest of the runtime.

## Test/Build Signals
Tests should cover moving into allocated and unallocated targets, character wrapper calls, rank-preserving descriptor transfer, and post-move behavior of the source descriptor.
