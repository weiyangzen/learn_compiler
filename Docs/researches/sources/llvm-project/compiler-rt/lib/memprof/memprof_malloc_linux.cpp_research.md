# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_malloc_linux.cpp

## Purpose
Defines Linux malloc-family replacement functions for MemProf. These ELF-visible interceptors replace libc allocation APIs and route them into the MemProf allocator with stack capture.

## Important APIs/Data Structures
Important APIs include interceptors for `free`, `cfree`, sized free variants, `malloc`, `calloc`, `realloc`, `reallocarray`, `memalign`, `__libc_memalign`, `aligned_alloc`, `malloc_usable_size`, `mallinfo`, `mallopt`, `posix_memalign`, `valloc`, `pvalloc`, `malloc_stats`, and `ReplaceSystemMalloc`. `DlsymAlloc` handles allocation during runtime initialization.

## Control Flow
The flow checks dlsym-owned allocations or initialization-time allocation first, ensures MemProf is initialized for allocation calls, captures malloc/free stack traces, delegates to `memprof_*` wrappers, and returns neutral mallinfo/mallopt values so libc malloc internals are not used.

## Dependencies
Depends on sanitizer platform guards, MemProf allocator/interceptor/internal/stack headers, allocator checks, errno helpers, dlsym allocator support, and TLS get-addr support.

## Integration Points
Integrates with `memprof_allocator.cpp`, runtime initialization, stats printing through `malloc_stats`, and sanitizer_common optional allocation APIs selected by `SANITIZER_INTERCEPT_*` macros.

## Risks
Risks include recursion during `dlsym`, missing optional interceptors, mismatched sized/aligned delete metadata, and behavior differences from libc for edge cases such as `realloc(ptr, 0)` that are delegated to allocator flags.

## Test/Build Signals
Build signals include Linux-only compilation and optional macro branches for allocator APIs. Tests should cover all malloc-family functions, dlsym-time allocation, mallinfo/mallopt stubs, malloc_stats output, and errno behavior on invalid alignment or overflow.

