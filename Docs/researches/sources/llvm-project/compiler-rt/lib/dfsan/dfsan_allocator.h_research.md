# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_allocator.h

## Purpose
`dfsan_allocator.h` declares the thread-local allocator storage used by the DFSan allocator. It intentionally hides the concrete sanitizer_common allocator cache type behind an opaque fixed-size buffer.

## Important APIs/Data Structures
- `DFsanThreadLocalMallocStorage` contains `allocator_cache`, an 8-byte-aligned opaque array sized for the allocator cache.
- `CommitBack()` is the only public method and flushes cached allocator state back into the global allocator.
- The constructor is private because instances live inside zero-initialized `DFsanThread` objects allocated by `mmap()`.

## Control Flow
The header has no runtime flow. `dfsan_thread.h` embeds `DFsanThreadLocalMallocStorage` in each `DFsanThread`; `dfsan_allocator.cpp` casts the opaque buffer to the real allocator cache type and commits it during thread destruction.

## Dependencies
- Includes `sanitizer_common/sanitizer_common.h` for `uptr`.
- Implemented by `dfsan_allocator.cpp`.
- Consumed by `dfsan_thread.h` and indirectly by `dfsan_thread.cpp`.

## Integration Points
- Bridges thread lifecycle management and allocator caching without exposing allocator template details in thread headers.
- `DFsanThread::Destroy()` calls `malloc_storage().CommitBack()` to return cached chunks before unmapping the thread object.

## Risks
- The opaque buffer size must remain large enough for `Allocator::AllocatorCache`; `dfsan_allocator.cpp` checks this with `CHECK_LE`.
- Because the object is expected to be zero-initialized, adding non-trivial fields or constructors could break `DFsanThread::Create()`.
- Alignment changes must preserve the allocator cache's requirements.

## Test/Build Signals
- Compile-time type changes in sanitizer_common allocator code can cause runtime `CHECK_LE` failures if the buffer is too small.
- Threaded allocation tests exercise this storage by allocating and freeing from multiple DFSan-managed threads.
