# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_malloc_mac.cpp

## Purpose
This Apple-only file adapts sanitizer_common's macOS malloc-zone interception machinery to TSan's allocator and shadow-memory model. It defines the macro contract consumed by `sanitizer_malloc_mac.inc`.

## Important APIs/Data Structures
The file does not directly define public functions; instead it defines macros such as `COMMON_MALLOC_MALLOC`, `COMMON_MALLOC_REALLOC`, `COMMON_MALLOC_CALLOC`, `COMMON_MALLOC_POSIX_MEMALIGN`, `COMMON_MALLOC_FREE`, `COMMON_MALLOC_SIZE`, and zone metadata such as `COMMON_MALLOC_ZONE_NAME`. These macros call TSan allocator functions including `user_alloc`, `user_realloc`, `user_calloc`, `user_posix_memalign`, `user_valloc`, and `user_free`.

## Control Flow
When sanitizer_common's macOS malloc include expands, malloc-zone callbacks enter the TSan interceptor scope, use internal allocation if running inside the symbolizer, otherwise allocate/free through TSan's allocator, and invoke malloc/free hooks. Sized and aligned sized frees reuse the normal free path. Unknown realloc attempts are reported through `Report`.

## Dependencies
It depends on Apple platform gating, sanitizer errno definitions, `tsan_interceptors.h`, `tsan_stack_trace.h`, and `tsan_mman.h`, plus the shared `sanitizer_malloc_mac.inc` implementation.

## Integration Points
This file is the macOS counterpart to malloc-family interceptors in `tsan_interceptors_posix.cpp`. It integrates Darwin malloc zones with TSan heap metadata, shadow memory reset/write imitation, sanitizer allocator interface queries, and user malloc/free hooks.

## Risks
The behavior is macro-expanded from sanitizer_common, so macro names and semantics must stay aligned. macOS malloc zone ABI changes can affect interception. Hook calls can allocate on Apple platforms, which is why locking macros are intentionally empty here.

## Test/Build Signals
Build signal is `SANITIZER_APPLE` with `sanitizer_malloc_mac.inc` expansion. Tests should cover malloc/calloc/realloc/free, memalign/posix_memalign/valloc, malloc-size queries, malloc hooks, symbolizer allocation fallback, and malloc-zone behavior under TSan.
