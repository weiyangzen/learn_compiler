# Research: sources/gcc/libsanitizer/tsan/tsan_interceptors.h

## Purpose
Declares the common interceptor scaffolding used by TSan wrappers around libc, pthread, Apple, and other platform APIs.

## Important APIs/Data Structures
- `class ScopedInterceptor`
- `struct TsanInterceptorContext`
- `LibIgnore *libignore()`
- `MustIgnoreInterceptor(ThreadState *thr)`
- Macro layer: `SCOPED_INTERCEPTOR_RAW`, `SCOPED_TSAN_INTERCEPTOR`, `SCOPED_TSAN_INTERCEPTOR_USER_CALLBACK_START/END`, `TSAN_INTERCEPTOR`, alias helpers, and common-interceptor adapter macros.

## Control Flow
Interceptors generally create a `ScopedInterceptor`, validate that the real function pointer exists, skip instrumentation when `MustIgnoreInterceptor` says the runtime is not ready or is intentionally ignoring accesses, and otherwise run TSan memory or synchronization logic around the real call. User callback boundaries temporarily disable interceptor ignoring so user code executes under normal TSan observation.

## Dependencies
Depends on TSan runtime state, sanitizer stacktrace support, libignore handling, and Apple-specific write-lock policy macros where applicable.

## Integration Points
Included by all major TSan interceptor implementation files. It is the central policy layer that keeps wrappers consistent across platforms.

## Risks
A mistake in these macros affects nearly every interceptor simultaneously. `MustIgnoreInterceptor` encodes subtle policy around initialization, ignored libraries, and Apple internal write calls, so changing it can alter large parts of runtime behavior.

## Test/Build Signals
Because almost every interceptor includes this header, build breakage is immediate if it drifts. Runtime signals come from broad interceptor coverage across pthread/libc/libdispatch/Apple API tests.
