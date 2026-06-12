# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_interceptors.cpp

## Purpose
Provides standalone LSan interceptors for allocation, C++ new/delete, thread creation/join/detach/exit, process exit, selected libc lifecycle calls, and signal interceptors. It is the front door that records allocation stacks and keeps LSan's thread registry synchronized with user threads.

## Important APIs/Data Structures
Important APIs include interceptors for `malloc`, `free`, sized free variants, `calloc`, `realloc`, `reallocarray`, `posix_memalign`, `valloc`, `memalign`, `__libc_memalign`, `aligned_alloc`, `malloc_usable_size`, C++ operators, `pthread_create`, `pthread_join`, `pthread_detach`, `pthread_exit`, `_exit`, `__cxa_atexit`, `atexit`, `pthread_atfork`, `strerror`, and `InitializeInterceptors`. `DlsymAlloc` handles allocations during runtime initialization.

## Control Flow
Allocation interceptors ensure LSan is initialized, capture a malloc stack, and delegate to `lsan_*` allocator functions. Thread interceptors wrap pthread start routines with `ThreadStartFunc`, register arguments in `ThreadArgRetval`, start/finish LSan thread contexts, and handle joins or detaches. Initialization registers available interceptors conditionally by platform feature macros.

## Dependencies
Depends on interception support, sanitizer allocator/report/platform headers, `lsan.h`, `lsan_allocator.h`, `lsan_common.h`, and `lsan_thread.h`. POSIX-specific code also uses pthread primitives and sanitizer signal interceptors.

## Integration Points
Integrates with allocator metadata by routing all allocation APIs to LSan allocation wrappers, with common leak checking by registering dlsym allocations as root regions, and with thread scanning by keeping `ThreadRegistry` and argument/return-value tracking accurate. `_exit` maps reported leaks to configured exit codes.

## Risks
Risks include recursive initialization, missing optional interceptors on a platform, inaccurate detached-thread state, stale argument tracking for join/detach paths, and C++ operator ABI differences. Allocations made inside `pthread_create` are intentionally disabled to avoid false leaks from pthread internals.

## Test/Build Signals
Build signals include many `SANITIZER_INTERCEPT_*`, `SANITIZER_POSIX`, `SANITIZER_APPLE`, and `SANITIZER_FUCHSIA` branches. Tests should cover each allocation API, C++ aligned and nothrow forms, pthread lifecycle variants, dlsym-time allocation, `_exit` status rewriting, and static-linking rejection.

