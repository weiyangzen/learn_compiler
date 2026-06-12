# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_allocator.cpp

## Purpose
`dfsan_allocator.cpp` implements the DFSan heap allocator wrappers. It routes malloc-family calls through sanitizer_common's combined allocator, tracks requested allocation sizes, clears shadow/origin metadata on allocation and free, and exposes sanitizer allocator introspection APIs.

## Important APIs/Data Structures
- `Metadata` stores the user-requested allocation size for each block.
- `DFsanMapUnmapCallback` clears labels for allocator map/unmap events.
- `AP64` defines the primary allocator address space, metadata size, size-class map, and map/unmap callback.
- `allocator`, `fallback_allocator_cache`, and per-thread allocator caches provide allocation storage.
- Public internal wrappers include `dfsan_malloc()`, `dfsan_calloc()`, `dfsan_realloc()`, `dfsan_reallocarray()`, `dfsan_valloc()`, `dfsan_pvalloc()`, `dfsan_aligned_alloc()`, `dfsan_memalign()`, `dfsan_posix_memalign()`, and `dfsan_deallocate()`.
- Sanitizer allocator interface functions expose current bytes, heap size, ownership, allocation begin, and allocation size.

## Control Flow
`dfsan_allocator_init()` initializes allocator policy, release interval, and maximum allocation size from common sanitizer flags. Allocation requests validate size, RSS limits, and alignment, choose a current-thread cache when available or a locked fallback cache during early/runtime edge cases, allocate a block, record requested size, and clear labels when zeroing or `zero_in_malloc` is enabled.

Deallocation reads and clears metadata, optionally zeroes labels under `zero_in_free`, and returns the block through the current thread's cache or fallback cache. Reallocation shrinks in place when possible, clearing newly exposed bytes if needed; otherwise it allocates a new block, copies application bytes plus shadow/origin metadata via `dfsan_copy_memory()`, and frees the old block.

## Dependencies
- `dfsan.h` for label clearing and memory-copy taint transfer.
- `dfsan_flags.h` for `zero_in_malloc` and `zero_in_free`.
- `dfsan_thread.h` for per-thread malloc storage.
- Sanitizer allocator, allocator checks, allocator reports, errno helpers, and common flags.
- `dfsan_platform.h` must keep allocator mapping ranges synchronized with the `kAllocatorSpace` constants here.

## Integration Points
- `dfsan_interceptors.cpp` forwards libc allocation functions to these wrappers.
- `dfsan_new_delete.cpp` forwards C++ new/delete operators to these wrappers.
- `DFsanThreadLocalMallocStorage::CommitBack()` drains per-thread caches during thread teardown.
- `__sanitizer_get_*` functions support sanitizer allocator introspection used by tests and tooling.

## Risks
- Allocator address ranges are duplicated in `dfsan_platform.h`; drifting constants can break startup layout checks.
- `AllocationSizeFast()` assumes the pointer is an allocation begin and relies on external DCHECK validation.
- Zeroing labels on free is controlled by a flag; disabling it may expose stale taint if memory is reused without explicit clearing elsewhere.
- Early allocations before `DFsanThread` is installed use a global fallback cache and mutex, so initialization ordering matters.

## Test/Build Signals
- Build requires sanitizer_common allocator templates and supported 64-bit DFSan platforms.
- Allocation tests should cover overflow handling, alignment validation, realloc growth/shrink, `posix_memalign`, zeroing behavior, and sanitizer allocation interface functions.
- Failure paths report allocation-too-big, RSS limit, calloc/reallocarray overflow, invalid alignment, or OOM through sanitizer_common reporting.
