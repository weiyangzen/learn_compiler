# Research: sources/llvm-project/compiler-rt/lib/asan/asan_suppressions.cpp

## Purpose
`asan_suppressions.cpp` implements ASan suppression parsing and matching for interceptors, stack-trace-based interceptor suppressions, ODR violations, and alloc/dealloc mismatch reports.

## Important APIs/Data Structures
- `suppression_ctx` is a placement-new `SuppressionContext` stored in an aligned static buffer.
- Suppression type strings include `interceptor_name`, `interceptor_via_fun`, `interceptor_via_lib`, `odr_violation`, and `alloc_dealloc_mismatch`.
- Weak `__asan_default_suppressions()` supplies built-in/user override suppression text.
- Query functions include `IsInterceptorSuppressed()`, `HaveStackTraceBasedSuppressions()`, `IsODRViolationSuppressed()`, `IsAllocDeallocMismatchSuppressed()`, and `IsStackTraceSuppressed()`.

## Control Flow
`InitializeSuppressions()` constructs the suppression context, parses the file from `flags()->suppressions`, and parses the weak default string. Name-based checks directly match the relevant suppression type. Stack-based checks symbolize each PC, then match function names or module names depending on available suppression kinds.

## Dependencies
The file depends on ASan flags/internal definitions, stack traces, sanitizer placement new, sanitizer suppressions, and the sanitizer symbolizer.

## Integration Points
- `asan_rtl.cpp` initializes suppressions after sanitizer/LSan setup.
- Interceptors query name or stack suppressions to avoid reporting known external issues.
- ODR and allocation/deallocation mismatch report paths can suppress diagnostics based on global names or stack frames.

## Risks
- All query functions assume `InitializeSuppressions()` has already run and `CHECK(suppression_ctx)`.
- Symbolization during suppression matching can be expensive and depends on symbolizer availability.
- Suppression type spelling is user-facing; changing strings breaks existing suppression files.

## Test/Build Signals
- Tests should cover file-based and `__asan_default_suppressions()` input.
- Stack suppressions should match both function and library/module names.
- ODR and alloc/dealloc mismatch tests should verify suppressed reports are omitted while unrelated reports still fire.
