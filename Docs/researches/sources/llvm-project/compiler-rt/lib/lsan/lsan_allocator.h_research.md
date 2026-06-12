# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_allocator.h

## Purpose

`lsan_allocator.h` declares the standalone LeakSanitizer allocator interface and configures the primary allocator parameters for supported address-space models.

## Important APIs and Data Structures

The header declares allocation APIs `Allocate`, `Deallocate`, `Reallocate`, `GetMallocUsableSize`, `ForEachChunk`, allocator cache lifecycle functions, and malloc-family wrappers. The main metadata structure is `ChunkMetadata`, with fields for allocated state, `ChunkTag`, requested size, and stack trace id. It defines allocator parameter templates `AP32` or `AP64`, `PrimaryAllocator`, `Allocator`, and `AllocatorCache`.

## Control Flow

Runtime code initializes the allocator once, initializes/destroys per-thread caches, and routes public malloc-family calls through the declared wrappers. Leak scanning iterates chunks and queries metadata through definitions provided in the implementation file.

## Dependencies

The header depends on sanitizer allocator templates, sanitizer common/internal definitions, and `lsan_common.h` for leak tags and callback types.

## Integration Points

`lsan_allocator.cpp` implements this interface. LSan interceptors call the malloc-family declarations, LSan thread code manages allocator caches, and common leak detection consumes chunk metadata.

## Risks

Allocator address-space constants are platform-sensitive, with special cases for Fuchsia, PowerPC64, RISC-V64, Apple, and Android AArch64. `ChunkMetadata` bitfield layout must fit allocator metadata and remain compatible with leak-scanner expectations.

## Test/Build Signals

Signals include successful builds for 32-bit and 64-bit allocator configurations, correct size-class-map selection, allocator cache lifecycle stability, and leak reports that correctly distinguish direct leaks, ignored chunks, and requested sizes.
