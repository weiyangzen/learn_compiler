# Research: sources/gcc/libsanitizer/asan/asan_allocator.cpp

## Purpose
This is ASan's main heap allocator implementation. It wraps the shared sanitizer allocator with ASan-specific chunk metadata, redzone poisoning, quarantine handling, allocation/free mismatch checks, stack capture, and exported malloc/new-family entry points.

## Important APIs/Data Structures
Core metadata types are `ChunkHeader`, `ChunkBase`, `AsanChunk`, and `LargeChunkHeader`, which encode chunk state, allocation type, requested size, alignment, and alloc/free stack context. `Allocator` owns the underlying `AsanAllocator`, `AsanQuarantine`, fallback caches, and redzone policy. Exported APIs include `asan_malloc`, `asan_free`, `asan_realloc`, `asan_memalign`, `asan_new`/`asan_delete` variants, `FindHeapChunkByAddress`, allocator option getters/setters, and the public sanitizer interfaces such as `__sanitizer_get_allocated_size`.

## Control Flow
Initialization starts with `InitializeAllocator`, which seeds allocator/quarantine policy from `AllocatorOptions`. Allocation flows through `Allocator::Allocate`: it ensures ASan is initialized, checks RSS and size limits, computes alignment and adaptive redzone size, allocates from the combined allocator, sets chunk metadata and stack ids, poisons left and right redzones, optionally fills user memory, and returns the user pointer. Deallocation validates ownership and alloc/dealloc pairing, records free context, poisons freed memory, pushes the chunk into quarantine, and later `QuarantineCallback::Recycle` returns it to the underlying allocator. Reinitialization applies new options and repoisons existing chunks' redzones. Lookup paths such as `FindHeapChunkByAddress` and `AllocationSize` inspect allocator metadata for reports, debugging, and external interfaces.

## Dependencies
The file depends heavily on `asan_mapping.h` and `asan_poisoning.h` for shadow-memory updates, `asan_report.h` for reporting invalid frees and OOM, `asan_thread.h` and `asan_stack.h` for thread ids and stack capture, and sanitizer-common allocator/quarantine primitives. It also integrates with LSan through exported functions and `LsanMetadata`.

## Integration Points
This is the central backend for heap-related descriptions in `asan_descriptions.cpp`, debugger helpers in `asan_debugging.cpp`, and many error types in `asan_errors.cpp`. Runtime flag handling in `asan_flags.cpp` and activation logic in `asan_activation.cpp` feed allocator options into it. The leak sanitizer reaches in through the `__lsan` bridge for iteration, chunk tagging, and ownership checks.

## Risks
This file carries most ASan heap correctness risk: metadata corruption, stale chunk-state races during realloc/free, incorrect shadow poisoning, and subtle platform-specific allocator configuration issues. Reinitialization is especially sensitive because it changes policy while allocations already exist, and both primary and secondary allocator paths must preserve ASan's metadata and shadow invariants.

## Test/Build Signals
`Makefile.in` compiles this file directly into `libasan.la`, and its many exported C/C++ allocation entry points are core runtime ABI. The presence of explicit report calls for overflow, invalid alignment, mismatch, OOM, and ownership failures indicates that regression coverage is expected through libsanitizer allocator tests rather than through file-local assertions alone.
