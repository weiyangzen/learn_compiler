# Research: sources/gcc/libsanitizer/asan/asan_interceptors.h

## Purpose
Defines the private interface and platform-selection macros for ASan interceptors. This header decides which libc/runtime entry points should be intercepted on a given platform and exposes the initialization functions used by the runtime bootstrap.

## Important APIs/data structures
- `void InitializeAsanInterceptors();`
- `void InitializePlatformInterceptors();`
- `ASAN_INTERCEPT_*` feature macros controlling support for `longjmp`, exceptions, pthreads, `vfork`, join variants, `swapcontext`, and symbol aliases.
- `DECLARE_REAL(...)` declarations for common libc functions such as `memcmp`, `strlen`, `strchr`, `strstr`, and width-limited length helpers.
- `ASAN_INTERCEPT_FUNC`, `ASAN_INTERCEPT_FUNC_VER`, `ASAN_INTERCEPT_FUNC_VER_UNVERSIONED_FALLBACK`: helper macros that attempt to bind interceptors and emit diagnostic logging on failure.
- `AsanInterceptorContext`: entered through `ASAN_INTERCEPTOR_ENTER` to tag reports with interceptor names.

## Control flow
There is no executable logic beyond macros, but the file drives control flow elsewhere by enabling or disabling chunks of `asan_interceptors.cpp`. Platform probes select interception strategies at compile time, then the initialization code uses the binding macros here to register wrappers. On Apple, interception registration is largely a no-op because dyld-based interposition is used instead of explicit `INTERCEPT_FUNCTION` calls.

## Dependencies
- Includes `asan_interceptors_memintrinsics.h` and `asan_internal.h` for shared ASan types.
- Depends on `interception/interception.h` for `REAL`, `INTERCEPT_FUNCTION`, and override macros.
- Uses `sanitizer_platform.h` and `sanitizer_platform_interceptors.h` for target feature detection.

## Integration points
- Central policy header consumed by `asan_interceptors.cpp`, allocator interceptors, and any file using `REAL(...)` declarations.
- Couples sanitizer-common interceptor generation with ASan-specific runtime reporting and initialization.
- Acts as the compile-time handshake between platform configuration and the actual interception implementation.

## Risks
- Incorrect feature gating can either omit needed wrappers or enable unsupported ones, producing link errors or runtime crashes.
- Versioned symbol handling differs by libc and platform; fallback behavior is intentionally best-effort.
- The header’s macro-heavy design makes behavior hard to reason about without reading the matching `.cpp` file and target defines.

## Test/build signals
- Successful builds on each supported platform validate the macro matrix more than unit tests do.
- Runtime `VReport` messages from `ASAN_INTERCEPT_FUNC*` are the main signal for missing interceptions.
- Fuchsia-specific exclusion is explicit: only memintrinsic replacements remain active there.
