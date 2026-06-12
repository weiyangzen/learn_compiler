# Research: sources/gcc/libsanitizer/tsan/tsan_interceptors_memintrinsics.cpp

## Purpose
Defines TSan-visible wrappers for memory intrinsics like `memcpy`, `memmove`, and `memset` using the shared sanitizer common interceptor implementations.

## Important APIs/Data Structures
- Exported C functions: `__tsan_memcpy`, `__tsan_memset`, `__tsan_memmove`.
- Common interceptor macros from `sanitizer_common_interceptors_memintrinsics.inc`.
- `TsanInterceptorContext`-compatible local `ctx` usage through the common macros.

## Control Flow
Each wrapper creates the interceptor context expected by the shared memintrinsics macros and then dispatches to the appropriate macro implementation. `__tsan_memcpy` chooses either memcpy or memmove instrumentation depending on whether the platform differentiates them.

## Dependencies
Depends on `tsan_interceptors.h`, `tsan_interface.h`, and the common sanitizer memintrinsics interceptor include file. The file also defines `SANITIZER_COMMON_NO_REDEFINE_BUILTINS` to avoid builtin redefinition conflicts.

## Integration Points
Used by instrumented code or runtime paths that need explicit TSan memory intrinsic entry points, ensuring bulk memory operations generate the right read/write instrumentation.

## Risks
These wrappers are thin, so most risk lives in the shared interceptor include, but signature or macro-context mismatches here would silently break instrumentation of very common operations.

## Test/Build Signals
Strong signals come from broad TSan regression coverage because `memcpy`/`memmove`/`memset` are pervasive. Successful linkage of the exported wrappers is also important for compiler-inserted runtime calls.
