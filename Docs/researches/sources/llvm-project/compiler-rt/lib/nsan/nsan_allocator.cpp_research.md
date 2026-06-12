# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_allocator.cpp

## Purpose
This file implements NSan's allocator backend and sanitizer allocator interface. It allocates application memory from a sanitizer allocator, maintains requested-size metadata, clears/poisons NSan shadow type state on allocation and free, and supports libc allocation semantics.

## Important APIs/Data Structures
The local `Metadata` stores `requested_size`. `AP64` configures `SizeClassAllocator64` with heap base `Mapping::kHeapMemBeg`, 4 TB allocator space, metadata size, default size classes, and local address-space view. Public namespace APIs implement `NsanAllocatorInit`, `NsanDeallocate`, and all `nsan_*` allocation functions. Extern "C" sanitizer allocator APIs include `__sanitizer_get_current_allocated_bytes`, `__sanitizer_get_heap_size`, `__sanitizer_get_ownership`, and allocated-size queries.

## Control Flow
Initialization configures allocator return-null behavior, allocator release interval, and max allocation size. Allocation validates size/RSS limits, chooses a per-thread or fallback cache, allocates, records metadata, optionally zeroes primary allocations, marks value types unknown, runs malloc hooks, and returns the pointer. Reallocation either shrinks in place, marks newly exposed bytes unknown, or allocates/copies shadow values/deallocates. Free runs hooks, optionally poisons freed bytes, and returns memory through the current thread cache or fallback cache.

## Dependencies
The implementation depends on interception declarations for real `memcpy`/`memset`, NSan shadow helpers and flags, platform mapping, thread-local malloc storage, sanitizer allocator/check/report/common/errno APIs.

## Integration Points
Malloc interceptors and C++ new/delete interceptors call this layer. Thread management initializes and commits per-thread caches. Shadow-copy helpers from `nsan.cpp` preserve annotations during realloc.

## Risks
Allocator metadata must remain consistent with sanitizer allocator block ownership. Fallback cache use during early or unusual thread states must be locked. Incorrect shadow clearing on allocate/realloc/free would produce stale numerical shadow values.

## Test/Build Signals
Build linkage checks sanitizer allocator interface symbols. Runtime signals include successful intercepted malloc/calloc/realloc/free, aligned allocation behavior, ownership/allocated-size queries, and absence of stale shadow values after reuse.
