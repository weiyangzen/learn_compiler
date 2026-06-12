# Research: sources/llvm-project/compiler-rt/lib/asan/asan_allocator.cpp

## Purpose

`asan_allocator.cpp` implements ASan's allocator: redzone sizing, chunk metadata, shadow poisoning, quarantine, malloc/calloc/realloc/aligned allocation wrappers, C++ new/delete wrappers, allocator option reconfiguration, LSan metadata access, and sanitizer allocator interface functions.

## Important APIs/Data Structures

Core internal structures are `ChunkHeader`, `ChunkBase`, `AsanChunk`, `LargeChunkHeader`, `QuarantineCallback`, `AsanQuarantine`, and the static `Allocator instance`. Important states are `CHUNK_INVALID`, `CHUNK_ALLOCATED`, and `CHUNK_QUARANTINE`. Exposed functions include `InitializeAllocator()`, `ReInitializeAllocator()`, `FindHeapChunkByAddress()`, all `asan_*` allocation/deallocation wrappers, `__lsan` allocator hooks, and `__sanitizer_get_*` allocator interface functions.

## Control Flow

Allocation initializes ASan if needed, checks RSS and size limits, normalizes zero-size and alignment requests, computes redzone size, allocates from primary or secondary allocator, lays out chunk metadata before user memory, poisons redzones, unpoisons usable bytes, optionally fills memory, records allocation stack/thread, sets LSan tag, marks the chunk allocated, and runs malloc hooks. Deallocation validates ownership and hooks, atomically moves an allocated chunk to quarantine, reports double/invalid frees or mismatch conditions, records free stack/thread, and queues the chunk for quarantine. Recycling fills freed memory, poisons it as freed, eventually marks it invalid and returns it to the underlying allocator.

## Dependencies

The implementation depends on ASan mapping, poisoning, reporting, stacks, suppressions, thread state, LSan common hooks, sanitizer_common allocators, quarantine, flags, errno, stack depot, and atomic/list utilities.

## Integration Points

Malloc and new/delete interceptors call these wrappers. Diagnostic code uses chunk lookup and `AsanChunkView`. Activation calls allocator reinitialization. LSan uses the `__lsan` namespace hooks to lock the allocator, iterate chunks, inspect metadata, and ignore objects. The sanitizer allocator public API exposes size/ownership/purge queries to user tooling.

## Risks

Correctness depends on atomic chunk-state transitions, stable metadata layout, redzone shadow values, and avoiding races between realloc/free or double-free reports. Platform-specific behavior includes Windows zero-size allocation reporting and AIX vector allocation alignment. Reinitialization must re-poison existing chunks without corrupting allocator internals. Large-chunk headers must be cleared before allocator internals reuse memory.

## Test/Build Signals

Runtime tests should cover malloc/calloc/realloc/reallocarray/valloc/pvalloc/memalign/aligned_alloc/posix_memalign, size and alignment validation, double free, invalid free, alloc-dealloc mismatch, sized delete/free mismatch, quarantine reuse delay, malloc/free hooks, zero-size allocation behavior, LSan metadata iteration, and `__sanitizer_get_allocated_size()` failure on unowned pointers.
