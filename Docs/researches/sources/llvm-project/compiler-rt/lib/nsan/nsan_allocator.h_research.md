# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_allocator.h

## Purpose
This header declares the NSan allocator interface and per-thread allocator cache storage used by malloc/new interceptors and thread lifecycle code.

## Important APIs/Data Structures
`NsanThreadLocalMallocStorage` owns an opaque, 8-byte-aligned cache buffer sized for the sanitizer allocator cache and exposes `Init()` and `CommitBack()`. Runtime allocation APIs include `NsanAllocatorInit`, `NsanDeallocate`, `nsan_malloc`, `nsan_calloc`, `nsan_realloc`, `nsan_reallocarray`, `nsan_valloc`, `nsan_pvalloc`, `nsan_aligned_alloc`, `nsan_memalign`, and `nsan_posix_memalign`.

## Control Flow
The header contains declarations only. The intended flow is allocator initialization during `__nsan_init`, per-thread cache initialization from `NsanThread::Init`, cache commit/destroy from thread teardown, allocation through intercepted libc/C++ operators, and deallocation through `NsanDeallocate`.

## Dependencies
It depends on `sanitizer_common/sanitizer_common.h` for `uptr` and allocator-adjacent common definitions.

## Integration Points
`nsan_allocator.cpp` implements these declarations. `nsan_malloc_linux.cpp`, `nsan_new_delete.cpp`, and `nsan_thread.{h,cpp}` use them to route allocation APIs and bind caches to NSan thread state.

## Risks
The cache buffer is intentionally opaque and sized by convention. If the underlying allocator cache grows beyond this buffer, `GetAllocatorCache` in the implementation will fail its size check or memory corruption could result if checks drift.

## Test/Build Signals
Compilation verifies API availability. Runtime allocator tests should cover malloc/calloc/realloc/aligned allocation paths, per-thread allocation, and sanitizer allocator interface queries.
