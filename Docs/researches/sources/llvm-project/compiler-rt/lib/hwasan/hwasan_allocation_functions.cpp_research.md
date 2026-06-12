# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_allocation_functions.cpp

## Purpose
This file exposes C allocation functions for HWASan and aliases libc allocation names to sanitizer-backed implementations when interception is enabled. It also provides a dlsym-time fallback allocator for allocations before HWASan initialization.

## Important APIs/Data Structures
The central helper is `DlsymAlloc`, derived from `DlSymAllocator`. Exported functions include `__sanitizer_malloc`, `__sanitizer_free`, `__sanitizer_calloc`, `__sanitizer_realloc`, `__sanitizer_reallocarray`, `__sanitizer_memalign`, `__sanitizer_posix_memalign`, `__sanitizer_malloc_usable_size`, and mallinfo/mallopt stubs. `INTERCEPTOR_ALIAS` maps libc symbols to these implementations.

## Control Flow
Allocation wrappers collect `GET_MALLOC_STACK_TRACE`, then call corresponding `hwasan_*` allocator APIs. `__sanitizer_malloc` ensures HWASan is initialized unless initialization is already running. Free-like wrappers first handle null and dlsym-owned pointers, then pass to `hwasan_free`.

## Dependencies
The file depends on `hwasan.h`, interception support, sanitizer dlsym allocator, allocator interface, mallinfo definitions, and platform interceptor macros. With leak sanitizer enabled, `DlsymAlloc` registers fallback allocations as root regions.

## Integration Points
This is the bridge between libc allocation entry points and `hwasan_allocator.cpp`. It is also the ABI provider for sanitizer allocation interface symbols used by external code and sanitizer common utilities.

## Risks
Early allocation before runtime initialization is delicate; incorrect `DlsymAlloc` selection can recurse or lose allocations. Alias behavior differs on Fuchsia and interceptor builds. Sized and aligned free support is conditional on platform macros.

## Test/Build Signals
Build signals include exported sanitizer allocation symbols and libc aliases. Runtime tests for malloc/calloc/realloc/free, dlsym paths, leak detection roots, and malloc usable size validate this file.
