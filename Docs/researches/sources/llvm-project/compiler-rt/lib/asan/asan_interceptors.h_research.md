# Research: sources/llvm-project/compiler-rt/lib/asan/asan_interceptors.h

## Purpose
This header declares ASan interceptor initialization and platform-selection macros used by the interceptor implementation.

## Important APIs/Data Structures
It declares `InitializeAsanInterceptors()` and `InitializePlatformInterceptors()`. It defines feature macros such as `ASAN_INTERCEPT_LONGJMP`, `ASAN_INTERCEPT_PTHREAD_CREATE`, `ASAN_INTERCEPT_SWAPCONTEXT`, `ASAN_INTERCEPT___CXA_THROW`, `ASAN_INTERCEPT_VFORK`, and interceptor registration wrappers.

## Control Flow
The header has no direct runtime flow, but its macros determine which interceptors are compiled and initialized. `ASAN_INTERCEPTOR_ENTER` creates an `AsanInterceptorContext` carrying the interceptor name for diagnostics and suppressions.

## Dependencies
It includes memintrinsic helpers, ASan internals, interception support, and sanitizer platform interceptor macros.

## Integration Points
`asan_interceptors.cpp` and memintrinsic code include this header. Platform files provide `InitializePlatformInterceptors`. Fuchsia bypasses general interception and only uses memintrinsic replacements.

## Risks
Incorrect platform predicates can produce missing symbols, duplicate interceptors, or unavailable real-function lookups. The Fuchsia guard must remain consistent with its platform file.

## Test/Build Signals
Cross-platform builds validate macro availability. Interceptor initialization tests and verbose runtime logs reveal failed function interception.
