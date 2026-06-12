# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_suppressions.cpp

## Purpose
Implements RTSan suppression-file parsing and suppression matching by function name or stack-frame function name.

## Important APIs/Data Structures
Defines an internal `ErrorType` enum from `rtsan_checks.inc`, `kSuppressionTypes`, `suppression_placeholder`, `suppression_ctx`, `InitializeSuppressions`, `IsStackTraceSuppressed`, and `IsFunctionSuppressed`.

## Control Flow
Initialization exits early when no suppressions file is configured; otherwise it placement-news a `SuppressionContext` in static storage and parses the configured file. Function suppression checks match the intercepted function name against the `function-name-matches` type. Stack suppression checks symbolize every PC in the trace and match frame function names against `call-stack-contains` suppressions.

## Dependencies
Depends on RTSan flags/check list, sanitizer_common suppression parser, symbolizer, placement new, stacktrace types, and common CHECK/UNREACHABLE utilities.

## Integration Points
`rtsan.cpp` initializes suppressions after flags and before runtime is marked initialized. `rtsan_assertions.h` calls function suppression before stack unwinding and stack suppression after unwinding.

## Risks
Stack suppression requires symbolization, which can be expensive and can fail to provide function names. The suppression context is only initialized once and has no teardown. Suppression file parse errors or missing files depend on sanitizer_common behavior. Function-name suppression uses intercepted wrapper names, not necessarily demangled user frames.

## Test/Build Signals
No listed dedicated suppression tests are present. Manual runs with `RTSAN_OPTIONS=suppressions=<file>` and both suppression kinds are useful signals, along with normal runtime initialization tests.

