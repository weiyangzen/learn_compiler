# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_allocator.cpp

## Purpose

`lsan_allocator.cpp` implements standalone LeakSanitizer allocation, deallocation, reallocation, metadata tagging, allocator statistics, and common leak-scanner allocator hooks.

## Important APIs and Data Structures

The file owns static `Allocator allocator` and `max_malloc_size`. Key functions include `InitializeAllocator`, `AllocatorThreadStart`, `AllocatorThreadFinish`, `Allocate`, `Deallocate`, `Reallocate`, `GetMallocUsableSize`, `PointsIntoChunk`, `IgnoreObject`, and libc-style wrappers such as `lsan_malloc`, `lsan_calloc`, `lsan_realloc`, `lsan_posix_memalign`, `lsan_valloc`, and `lsan_pvalloc`. It implements `LsanMetadata` accessors over `ChunkMetadata`.

## Control Flow

Initialization configures allocator null-return policy, release-to-OS interval, and max allocation size. Allocation normalizes zero size, enforces size/RSS limits, allocates from the combined allocator, optionally clears memory, records stack trace id and leak tag, and runs malloc hooks. Deallocation runs free hooks, clears the allocated byte atomically, and returns memory to the allocator. Reallocation temporarily unregisters the old chunk and restores metadata on failure.

## Dependencies

The file depends on sanitizer allocator interfaces, allocation checks/reports, errno handling, StackDepot, stack traces, LSan common metadata, and libc `memset`.

## Integration Points

Interceptors call the `lsan_*` wrappers for malloc-family APIs. Common LSan leak detection locks the allocator, iterates chunks, reads `LsanMetadata`, maps interior pointers with `PointsIntoChunk`, and honors ignored objects.

## Risks

Metadata updates must stay consistent with allocation state for leak scanning. Overflow and alignment checks must match libc APIs. Reallocation failure handling is delicate because the old pointer remains live. Size limits vary by architecture.

## Test/Build Signals

Signals include passing allocator API behavior, correct errno on invalid or failed allocations, working leak reports with stack traces, correct ownership/usable-size sanitizer interfaces, and stable chunk iteration during leak checking.
