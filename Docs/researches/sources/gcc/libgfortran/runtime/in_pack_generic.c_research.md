# Research: sources/gcc/libgfortran/runtime/in_pack_generic.c

## Purpose
Creates packed contiguous temporaries for general libgfortran array descriptors, using specialized fast paths for common scalar kinds and a generic memcpy traversal for the rest.

## Important APIs/data structures
- `internal_pack(gfc_array_char *source)`: exported entry point returning either the original base address or a newly allocated packed buffer.
- Dispatch is based on `GFC_DTYPE_TYPE_SIZE(source)` and fallback `GFC_DESCRIPTOR_SIZE(source)`.
- Specialized helpers such as `internal_pack_1`, `internal_pack_r8`, `internal_pack_c16`, etc., are selected when type/kind and alignment permit.
- Generic traversal uses descriptor rank, extents, strides, and element byte size.

## Control flow
- Null `base_addr` returns `NULL`.
- The function first dispatches by logical/physical type size to specialized packers, including guarded cases for 10-byte/16-byte real and complex kinds.
- If that fails, it tries alignment-based size dispatch for plain integer-width copies.
- The generic path determines whether the source is already contiguous by comparing expected linear stride progression against descriptor strides.
- Already-packed arrays return the original `base_addr`; non-contiguous arrays allocate a temporary and walk the source descriptor with an odometer loop, `memcpy`ing each element into packed order.

## Dependencies
- Includes `libgfortran.h` and `<string.h>`.
- Depends on many externally generated or architecture-specific specialized pack helpers.
- Uses runtime allocation through `xmallocarray`.

## Integration points
- Used anywhere the runtime needs contiguous storage for array arguments or temporaries, including intrinsic helpers and possibly generated call marshaling.
- Designed to pair with `internal_unpack` when temporaries must be copied back.

## Risks
- Returning the original base pointer for already-contiguous arrays means ownership is conditional; callers must know whether they may free the returned pointer.
- The file contains explicit hacks around real/complex kind discrimination when descriptor metadata stores only size, especially on `_Float128` targets.
- Generic byte-copy packing is semantically unsafe for elements requiring deep copy or type-aware operations, which is why class-specific logic exists elsewhere.

## Test/build signals
- Type-dispatch coverage is important: integers, logicals, reals, complexes, aligned and unaligned cases, and targets with optional 10/16-byte kinds.
- Non-contiguous slice packing tests are especially relevant.
- The FIXME comments are explicit maintenance signals that descriptor redesign would change this file materially.
