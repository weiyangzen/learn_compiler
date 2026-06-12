# Research: sources/gcc/libsanitizer/asan/asan_suppressions.h

## Purpose
`asan_suppressions.h` declares the internal ASan suppression APIs used by reporting and interceptor code.

## Important APIs/data structures
- `InitializeSuppressions()`
- `IsInterceptorSuppressed(const char *interceptor_name)`
- `HaveStackTraceBasedSuppressions()`
- `IsStackTraceSuppressed(const StackTrace *stack)`
- `IsODRViolationSuppressed(const char *global_var_name)`
- `IsAllocDeallocMismatchSuppressed(const StackTrace *stack)`
- It relies on `StackTrace` from `sanitizer_stacktrace.h`.

## Control flow
The header itself contains declarations only, but the intended sequence is clear: runtime startup calls `InitializeSuppressions()`, then hot paths can cheaply query for suppression matches before deciding whether to emit or escalate a report. `HaveStackTraceBasedSuppressions()` is especially important as a precheck to avoid unnecessary symbolization work.

## Dependencies
- `asan_internal.h` for ASan runtime basics.
- `sanitizer_common/sanitizer_stacktrace.h` for `StackTrace`.

## Integration points
- Included by ASan report/interceptor code that needs suppression decisions.
- Implemented by `asan_suppressions.cpp`.

## Risks
- The API relies on callers respecting initialization ordering; the implementation enforces this with `CHECK`s rather than a lazy-init fallback.
- Because it is an internal header, any signature drift has immediate impact on multiple report paths.

## Test/build signals
- Compile success across the report and interceptor layers is the main build signal.
- Stack-trace suppression behavior is worth runtime coverage because several declarations here exist solely to avoid expensive suppressed reports.
