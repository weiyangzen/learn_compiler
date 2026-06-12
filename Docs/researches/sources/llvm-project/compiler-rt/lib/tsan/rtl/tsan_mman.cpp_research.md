# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_mman.cpp

## Purpose
This file implements TSan's user and internal allocation machinery. It connects sanitizer allocator operations with heap metadata, shadow-memory initialization/freeing, fork safety, allocation reports, signal-unsafe diagnostics, malloc hooks, and sanitizer allocator interface queries.

## Important APIs/Data Structures
Key data structures are `MapUnmapCallback`, the placement-new global `Allocator`, `GlobalProc`, and `ScopedGlobalProcessor`. Important APIs include allocator lifecycle functions, `user_alloc_internal`, malloc-family helpers, `OnUserAlloc`, `OnUserFree`, `user_alloc_usable_size`, `Alloc`, `FreeImpl`, sanitizer allocator statistics functions, and `__tsan_on_thread_idle`.

## Control Flow
Initialization configures allocator return-null behavior, release intervals, and max allocation size. User allocation checks size, RSS, and OOM conditions, allocates through the current processor cache, records metadata with `OnUserAlloc`, and imitates writes or resets shadow. Freeing uses `ScopedGlobalProcessor` when a thread lacks a processor, removes metadata with `OnUserFree`, marks freed ranges, and deallocates. Fork hooks lock internal allocator state, primary allocator state on non-Apple, and stack depot state.

## Dependencies
Dependencies include sanitizer allocator checks/interface/reports, common helpers, errno, placement new, stack depot, TSan flags, interface declarations, reports, and core RTL. It depends on TSan platform shadow/meta mappings.

## Integration Points
Malloc interceptors in POSIX and macOS files call these helpers. Java heap callbacks reuse `OnUserAlloc`. Report generation uses allocation metadata and stack traces. Processor lifecycle code initializes and destroys allocator caches.

## Risks
Allocator paths run during early initialization, late teardown, fork, symbolization, and signal contexts, so reentrancy is delicate. Shadow/meta release math assumes large mmap allocator properties. Incorrect metadata updates can cause false heap reports, missed use-after-free modeling, or allocator ownership query failures.

## Test/Build Signals
Tests should cover all malloc-family helpers, overflow and invalid alignment diagnostics, allocator_may_return_null behavior, RSS/OOM reports, malloc/free hooks, usable-size queries, fork locking, signal-unsafe malloc reports, and idle cache swallowing.
