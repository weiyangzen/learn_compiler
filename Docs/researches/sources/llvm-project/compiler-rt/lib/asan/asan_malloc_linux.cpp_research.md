# Research: sources/llvm-project/compiler-rt/lib/asan/asan_malloc_linux.cpp

## Purpose
This file provides malloc-family interceptors for Linux, Fuchsia, BSDs, Solaris, Haiku, and AIX by defining replacement allocation symbols.

## Important APIs/Data Structures
It defines `DlsymAlloc` for allocations needed before ASan initialization, interceptors for `malloc`, `free`, `calloc`, `realloc`, `reallocarray`, `memalign`, `aligned_alloc`, `posix_memalign`, `valloc`, `pvalloc`, `malloc_usable_size`, `mallinfo`, `mallopt`, `malloc_stats`, and AIX vector allocators. Android dispatch structures `MallocDebugK` and `MallocDebugL` support bionic malloc dispatch replacement.

## Control Flow
Before ASan init, `DlsymAlloc` services allocator requests and registers roots with LSan. Normal interceptors capture stack traces and forward to ASan allocator routines. Android `ReplaceSystemMalloc()` patches `__libc_malloc_dispatch` based on detected dispatch layout.

## Dependencies
It depends on ASan allocator/interceptors/internal/stack, LSan, sanitizer allocator checks, dlsym allocator support, errno, and platform macros.

## Integration Points
Core runtime calls `ReplaceSystemMalloc`. Interceptors route allocation metadata into ASan allocator reports and LSan root management.

## Risks
Early allocation recursion is delicate. Platform-specific allocator signatures and dispatch layouts can drift. `reallocarray` explicitly initializes ASan before use.

## Test/Build Signals
Allocator tests should cover every enabled malloc variant, early dlsym allocations, Android dispatch replacement, AIX vector alignment, and LSan root handling.
