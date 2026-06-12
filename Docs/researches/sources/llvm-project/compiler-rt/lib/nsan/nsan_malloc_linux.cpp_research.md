# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_malloc_linux.cpp

## Purpose
This file defines ELF-platform malloc-family interceptors for NSan and routes allocation calls to the NSan allocator after initialization.

## Important APIs/Data Structures
The local `DlsymAlloc` derives from `DlSymAllocator` and handles allocations before `nsan_initialized` is true. Interceptors cover `aligned_alloc`, `calloc`, `free`, `malloc`, `realloc`, optional `reallocarray`, `posix_memalign`, optional `memalign`, and optional `__libc_memalign`. `InitializeMallocInterceptors` registers these functions.

## Control Flow
Before full initialization, `calloc`, `malloc`, and `realloc` use `DlsymAlloc` so dynamic-loader allocations can proceed safely. `free` detects null pointers and Dlsym-owned pointers before delegating to `NsanDeallocate`. Once initialized, calls are routed to `nsan_*` allocator functions.

## Dependencies
The file depends on interception support, `nsan.h`, `nsan_allocator.h`, sanitizer dlsym allocator support, sanitizer platform/interceptor feature macros, and stacktrace/common headers.

## Integration Points
`InitializeInterceptors` calls `InitializeMallocInterceptors`. `nsan_allocator.cpp` implements the allocation functions. C++ operator interceptors in `nsan_new_delete.cpp` also use the same allocator backend.

## Risks
This file is excluded on Apple and Windows. Early allocation handling is sensitive: using the regular allocator too early could recurse through unresolved interceptors, while failing to recognize Dlsym-owned pointers in `free` could corrupt allocator state.

## Test/Build Signals
Build signals depend on platform macros such as `SANITIZER_INTERCEPT_REALLOCARRAY` and `SANITIZER_INTERCEPT_MEMALIGN`. Runtime signals include successful startup with dynamic-loader allocations, correct malloc/calloc/realloc/free behavior, and no crashes freeing early allocations.
