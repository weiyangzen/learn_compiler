# Research: sources/llvm-project/compiler-rt/lib/asan/asan_malloc_mac.cpp

## Purpose
This Apple-only file adapts the common sanitizer malloc-zone implementation to ASan allocator operations.

## Important APIs/Data Structures
It defines common malloc-zone macros mapping zone operations to `asan_malloc`, `asan_free`, `asan_realloc`, `asan_calloc`, `asan_memalign`, `asan_posix_memalign`, `asan_mz_size`, statistics filling, and lock hooks. It includes `sanitizer_malloc_mac.inc`, implements `HandleDlopenInit`, and defines `mi_extra_init`.

## Control Flow
The included common malloc-zone code expands using ASan macros. `HandleDlopenInit()` checks `APPLE_ASAN_INIT_FOR_DLOPEN`; when set, it initializes malloc-zone fields and lets dlopen-based initialization proceed. `mi_extra_init()` publishes LSan allocator range information through malloc introspection.

## Dependencies
It depends on ASan interceptors, report, stack, stats, LSan, and sanitizer common mac malloc-zone code.

## Integration Points
Apple runtime initialization uses this file for system malloc replacement. Symbolication and leak tools can inspect the allocator range via malloc introspection.

## Risks
Macro expansion must match the expected contract of `sanitizer_malloc_mac.inc`. Dlopen initialization relies on an explicit environment variable. Statistics layout is checked against `malloc_statistics_t`.

## Test/Build Signals
Apple allocator tests, malloc-zone introspection tests, dlopen initialization tests, and LSan allocator range checks validate this file.
