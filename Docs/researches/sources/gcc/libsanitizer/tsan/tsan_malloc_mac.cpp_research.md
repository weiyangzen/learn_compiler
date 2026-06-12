# Research: sources/gcc/libsanitizer/tsan/tsan_malloc_mac.cpp

## Purpose
This file wires the macOS malloc-zone interception layer to ThreadSanitizer’s allocator wrappers. It defines the macro contract consumed by `sanitizer_malloc_mac.inc` so Apple malloc APIs route through TSan’s allocation tracking.

## Important APIs/Data Structures
- Macro bindings such as `COMMON_MALLOC_MALLOC`, `COMMON_MALLOC_REALLOC`, `COMMON_MALLOC_CALLOC`, `COMMON_MALLOC_FREE`, `COMMON_MALLOC_MEMALIGN`, and `COMMON_MALLOC_POSIX_MEMALIGN`.
- Runtime allocation helpers: `user_alloc`, `user_realloc`, `user_calloc`, `user_free`, `user_memalign`, `user_valloc`.
- Internal allocator fallbacks for symbolizer mode: `InternalAlloc`, `InternalCalloc`, `InternalRealloc`, `InternalFree`.
- Hook integration: `invoke_malloc_hook` and `invoke_free_hook`.

## Control Flow
- The file is entirely macro configuration under `#if SANITIZER_APPLE`.
- Each configured malloc operation checks `in_symbolizer()` first, then either uses the internal allocator or enters a `SCOPED_INTERCEPTOR_RAW` region and calls the TSan user allocator wrapper.
- After successful user-facing allocation operations, malloc hooks are invoked; before free/realloc, free hooks fire on the old pointer.
- The included `sanitizer_malloc_mac.inc` consumes these macros to generate the actual zone API shims.

## Dependencies
- Apple-only platform guard from `sanitizer_platform.h`.
- Interceptor support from `tsan_interceptors.h`, stack tracing from `tsan_stack_trace.h`, and allocator wrappers from `tsan_mman.h`.
- Implementation template from `sanitizer_malloc_mac.inc`.

## Integration Points
- macOS system malloc zones integrate here rather than through the generic POSIX allocator interceptors alone.
- The file bridges sanitizer-common’s shared Apple malloc template with TSan-specific allocation and hook behavior.

## Risks
- Most semantics are encoded in macros, so subtle macro mismatches can alter generated code in non-obvious ways.
- Symbolizer mode has a separate allocator path; mixing symbolizer and normal allocation states incorrectly would be dangerous.
- The file only exists on Apple builds, so portability bugs can hide until platform-specific testing.

## Test/Build Signals
- `SANITIZER_APPLE` completely gates the file, making it a platform-only build artifact.
- The inclusion of a shared `.inc` template suggests cross-sanitizer consistency is expected, and local edits must preserve that template contract.

