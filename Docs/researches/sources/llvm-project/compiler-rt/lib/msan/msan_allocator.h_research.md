# Research: sources/llvm-project/compiler-rt/lib/msan/msan_allocator.h

## Purpose
Declares MSan thread-local allocator cache storage and allocator locking hooks used during thread lifecycle and fork handling.

## Important APIs/Data Structures
`MsanThreadLocalMallocStorage` contains an 8-byte-aligned opaque `allocator_cache` buffer and exposes `Init()` and `CommitBack()`. Free functions `LockAllocator()` and `UnlockAllocator()` force-lock the global allocator around fork.

## Control Flow
Threads initialize their allocator cache from `MsanThread::Init` and commit/destroy it from thread destruction. Fork handlers lock the allocator before fork and unlock it in parent or child.

## Dependencies
Includes sanitizer_common definitions. The actual cache interpretation is in `msan_allocator.cpp`, which casts the opaque buffer to `Allocator::AllocatorCache`.

## Integration Points
`MsanThread` owns one `MsanThreadLocalMallocStorage` instance. Allocation wrappers choose a per-thread cache when `GetCurrentThread()` is available and a global fallback cache otherwise. Platform fork handling in `msan_linux.cpp` uses the lock functions.

## Risks
The opaque buffer size and alignment must be sufficient for the allocator cache type. Because `MsanThread` is mmap-zeroed and has no constructor, this storage must remain valid in a zero-initialized state.

## Test/Build Signals
Runtime checks in `GetAllocatorCache` verify cache size. Threaded allocation tests, fork tests, and allocator stress tests indirectly validate the header contract.
