# Research: sources/llvm-project/compiler-rt/lib/tysan/tysan_interceptors.cpp

## Purpose
This file implements TypeSanitizer interceptors for libc memory, allocation, mapping, and string duplication functions so shadow type state follows real memory contents.

## Important APIs/data structures
It defines interceptors for `memset`, `memmove`, `memcpy`, `mmap`, `mmap64`, `strdup`, optional `__strdup`, `malloc`, `realloc`, `calloc`, `free`, `valloc`, optional aligned allocation functions, and `posix_memalign`. It also defines `DlsymAlloc` for allocations before TySan initialization and `InitializeInterceptors`.

## Control flow
Each interceptor calls the real function, then clears or copies type shadow for the affected region. Allocation and mapping functions mark returned memory as unknown. Early allocator calls use `DlsymAlloc` until the runtime is initialized. `InitializeInterceptors` optionally tunes libc malloc, registers all available interceptors, and guards against double initialization.

## Dependencies
It depends on interception macros, sanitizer common allocation for dlsym-time allocation, sanitizer platform feature macros, and `tysan/tysan.h`.

## Integration points
`__tysan_init` calls `InitializeInterceptors`. The interceptors preserve shadow consistency for programs using ordinary libc memory operations instead of compiler-emitted TySan hooks.

## Risks
Missing an interceptor causes stale type shadow after memory movement or allocation. Early initialization paths must avoid calling unresolved real libc functions. Some optional interceptors are platform-dependent and must match sanitizer common feature macros.

## Test/build signals
TySan lit tests involving `memcpy`, `memmove`, `memset`, allocation, and `mmap` should preserve or clear type state correctly. Link/runtime failures can indicate interceptor registration mismatches.
