# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_internal.h

## Purpose
This header configures the sanitizer runtime’s internal allocator and declares the core internal allocation entry points. It specializes the generic allocator templates into a concrete `InternalAllocator` used for metadata and bootstrap allocations.

## Important APIs/data structures
- `InternalSizeClassMap` aliases `CompactSizeClassMap`.
- `AP32` is the primary-allocator parameter block, defining address space, region size, metadata size, address-space view, map/unmap callback, and flags.
- `PrimaryInternalAllocator`, `InternalAllocator`, and `InternalAllocatorCache` are the concrete allocator types.
- Function declarations: `InternalAlloc`, `InternalRealloc`, `InternalReallocArray`, `InternalCalloc`, `InternalFree`, `InternalAllocatorLock`, `InternalAllocatorUnlock`, and `internal_allocator()`.

## Control flow
The header itself has no runtime logic, but it fixes important allocator policy choices: a 32-bit size-class primary allocator, no metadata, local address-space view, and a no-op map/unmap callback.

## Dependencies
It includes `sanitizer_allocator.h` and `sanitizer_internal_defs.h`.

## Integration points
`sanitizer_allocator.cpp` implements the declared functions using these type aliases. Other subsystems in this work item, including the dlsym allocator and LSan thread-context allocation, consume the resulting `InternalAlloc` APIs.

## Risks
The hardcoded `AP32` configuration bakes in address-space and region-size assumptions that are safe for the internal runtime allocator but could become limiting on unusual platforms. The comment explicitly notes that the size-class map could potentially be made more compact, so this area has tuning headroom and technical debt.

## Test/build signals
This is configuration-only code, but it is central to successful compilation of the internal allocator stack. Tests that exercise bootstrap allocation or force-lock behavior effectively validate the choices encoded here.
