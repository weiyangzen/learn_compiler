# Research: sources/gcc/libsanitizer/asan/asan_suppressions.cpp

## Purpose
`asan_suppressions.cpp` implements ASan suppression loading and lookup. It allows users or embedders to suppress selected interceptor reports, stack-trace-based reports, ODR violations, and alloc/dealloc mismatch diagnostics.

## Important APIs/data structures
- Global suppression state:
  - `suppression_placeholder`
  - `SuppressionContext *suppression_ctx`
  - suppression type strings: `interceptor_name`, `interceptor_via_fun`, `interceptor_via_lib`, `odr_violation`, `alloc_dealloc_mismatch`
- Weak default hook: `__asan_default_suppressions()`.
- Core functions:
  - `InitializeSuppressions()`
  - `IsInterceptorSuppressed(const char *)`
  - `HaveStackTraceBasedSuppressions()`
  - `IsODRViolationSuppressed(const char *)`
  - `IsAllocDeallocMismatchSuppressed(const StackTrace *)`
  - `IsStackTraceSuppressed(const StackTrace *)`
  - internal helper `IsAddrSuppressed(...)`

## Control flow
Initialization constructs a `SuppressionContext` in static storage via placement new, then parses suppressions first from the file designated by `flags()->suppressions` and then from the weak hook `__asan_default_suppressions()`. Lookup functions assert that initialization occurred, then perform type-specific matches.

Name-based suppression checks directly ask the context to match an interceptor or global variable name. Stack-trace-based checks symbolize PCs, iterate frames, and match either module names (`interceptor_via_lib`) or function names (`interceptor_via_fun` / `alloc_dealloc_mismatch`) against the configured suppression patterns. `HaveStackTraceBasedSuppressions()` provides a cheap precheck so the runtime can skip symbolization when no stack-based suppressions exist.

## Dependencies
- `asan_stack.h` for `StackTrace`.
- `sanitizer_common/sanitizer_suppressions.h` for `SuppressionContext`.
- `sanitizer_common/sanitizer_symbolizer.h` for symbolization and module lookup.
- `sanitizer_common/sanitizer_placement_new.h` for in-place construction.

## Integration points
- Runtime initialization in `asan_rtl.cpp` calls `InitializeSuppressions()`.
- Report-generation and interceptor code can consult these predicates before emitting diagnostics.
- The weak `__asan_default_suppressions()` hook allows user code or alternate runtimes to embed suppressions without a file.

## Risks
- Stack-based suppression matching requires symbolization, which is relatively expensive and can depend on late-initialized symbolizer state.
- Suppression type names are stringly typed; typo mismatches between config and code silently reduce effectiveness.
- `InitializeSuppressions()` assumes a single initialization pass; repeated or concurrent calls would violate the `CHECK_EQ(nullptr, suppression_ctx)` precondition.

## Test/build signals
- Successful parsing of `flags()->suppressions` is an integration signal for user-configured suppression files.
- The presence of both module-based and function-based suppression paths suggests targeted regression tests for each suppression type.
- The weak default hook is a build-time extensibility point that should remain linkable even when no user definition exists.
