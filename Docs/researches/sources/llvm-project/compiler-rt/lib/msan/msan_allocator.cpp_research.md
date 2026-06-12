# Research: sources/llvm-project/compiler-rt/lib/msan/msan_allocator.cpp

## Purpose
Implements the MSan allocator wrappers and allocator-interface exports, including allocation metadata, poisoning/unpoisoning behavior, origin tagging, realloc semantics, deallocation poisoning, and statistics queries.

## Important APIs/Data Structures
Internal structures include `Metadata { requested_size; }`, `MsanMapUnmapCallback`, platform-specific allocator parameter structs, `PrimaryAllocator`, `CombinedAllocator`, and `AllocatorCache`. Public MSan APIs include `MsanAllocatorInit`, `MsanDeallocate`, `msan_malloc`, `msan_calloc`, `msan_realloc`, `msan_reallocarray`, `msan_valloc`, `msan_pvalloc`, `msan_aligned_alloc`, `msan_memalign`, and `msan_posix_memalign`. It also exports `__sanitizer_get_*` allocator interface functions.

## Control Flow
Initialization configures allocator return-null behavior, release interval, and maximum allocation size. `MsanAllocate` checks size/RSS limits, allocates through the current thread cache or fallback cache, records requested size, poisons or clears user/padding memory, assigns heap/padding origins, unpoisons parameter TLS, and runs malloc hooks. Deallocation clears hooks/params, optionally poisons freed memory with deallocation origin, and returns the block through the thread or fallback cache. Realloc grows in place when possible or allocates/copies/frees otherwise.

## Dependencies
Depends on MSan mapping macros, flags, poisoning/origin helpers, thread-local malloc storage, sanitizer allocator infrastructure, allocator checks/reports, errno helpers, and malloc hooks.

## Integration Points
Called by C interceptors in `msan_interceptors.cpp` and C++ operators in `msan_new_delete.cpp`. Thread teardown commits allocator caches through `MsanThreadLocalMallocStorage`. Allocator address-space constants must match `MappingDesc::ALLOCATOR` in `msan.h`.

## Risks
Shadow/origin state must match allocation state, including padding and zeroed allocations. Fallback allocation paths are used before thread setup and require locking. Allocation-size and alignment checks must preserve libc semantics and sanitizer report behavior.

## Test/Build Signals
MSan tests that exercise malloc/calloc/realloc/free, origin tracking, OOM handling, and allocator interface functions are relevant. Build failures can occur if platform allocator parameters drift from supported layouts.
