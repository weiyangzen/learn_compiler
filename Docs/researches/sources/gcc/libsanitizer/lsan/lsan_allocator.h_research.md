# Research: sources/gcc/libsanitizer/lsan/lsan_allocator.h

## Purpose
This header declares the standalone LeakSanitizer allocator API and defines the allocator configuration and chunk metadata layout used by the runtime.

## Important APIs/data structures
- Core allocation API: `Allocate`, `Deallocate`, `Reallocate`, `GetMallocUsableSize`, `InitializeAllocator`, and allocator-thread lifecycle helpers.
- Leak-scanning support: `ForEachChunk`, `GetAllocatorCacheRange`, and `GetAllocatorCache`.
- `ChunkMetadata` stores allocation state, leak-classification tag, requested size, and stack trace ID in a compact bitfield layout.
- Allocator configuration templates `AP32` and `AP64` define address-space placement, metadata size, size-class maps, and mapping callbacks.
- Type aliases `PrimaryAllocator`, `Allocator`, and `AllocatorCache` bind those templates into concrete sanitizer allocator implementations.
- Public malloc-family wrapper declarations such as `lsan_malloc`, `lsan_calloc`, `lsan_reallocarray`, `lsan_valloc`, and `lsan_mz_size`.

## Control flow
The header itself is declarative, but it encodes platform-selection flow through `SANITIZER_CAN_USE_ALLOCATOR64` and several architecture/platform-specific address-space constants. That compile-time routing determines whether the runtime uses a 32-bit or 64-bit primary allocator and which size-class map it adopts.

## Dependencies
It depends on sanitizer allocator templates, common/internal definitions, and `lsan_common.h` for leak-classification types such as `ChunkTag`.

## Integration points
This file is the contract shared between `lsan.cpp`, `lsan_allocator.cpp`, and the rest of the LSan runtime that needs heap metadata or malloc-family entry points.

## Risks
Address-space constants and bitfield packing are sensitive to platform details. An error here would not just break compilation; it could corrupt allocator metadata or make the allocator unusable on a target architecture.

## Test/build signals
The file contains explicit platform tuning for Fuchsia, RISC-V, Apple, Android AArch64, and generic 64-bit targets, which signals active portability work. Its compact metadata layout and template aliases also make it a key compile-time contract for the allocator implementation.
