# Research: sources/llvm-project/compiler-rt/lib/asan/asan_suppressions.h

## Purpose
`asan_suppressions.h` declares ASan-private suppression initialization and query APIs.

## Important APIs/Data Structures
- `InitializeSuppressions()` initializes suppression parsing state.
- `IsInterceptorSuppressed()` checks direct interceptor-name suppressions.
- `HaveStackTraceBasedSuppressions()` indicates whether stack matching is needed.
- `IsStackTraceSuppressed()` checks function/library stack suppressions.
- `IsODRViolationSuppressed()` and `IsAllocDeallocMismatchSuppressed()` cover specific report classes.

## Control Flow
Runtime initialization calls `InitializeSuppressions()` once. Later interceptors and report paths call the query functions before deciding whether to emit diagnostics for suppressible errors.

## Dependencies
The header depends on ASan internal declarations and sanitizer common `StackTrace`.

## Integration Points
- Included by `asan_rtl.cpp` for initialization.
- Included by interceptor/reporting code that needs to honor suppressions.
- The implementation relies on sanitizer_common suppression and symbolization support.

## Risks
- Query calls before initialization will fail in the implementation.
- Suppression matching can require symbolized stack traces, so callers should avoid unnecessary stack matching when `HaveStackTraceBasedSuppressions()` is false.

## Test/Build Signals
- Build tests should include suppression users with and without stack-trace-based suppression types.
- Runtime tests should validate initialization ordering and behavior with empty suppression strings.
