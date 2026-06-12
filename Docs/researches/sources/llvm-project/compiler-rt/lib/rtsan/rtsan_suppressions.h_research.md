# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_suppressions.h

## Purpose
Declares RTSan suppression initialization and query helpers.

## Important APIs/Data Structures
Declares `InitializeSuppressions`, `IsStackTraceSuppressed(const __sanitizer::StackTrace &)`, and `IsFunctionSuppressed(const char *)`.

## Control Flow
No executable flow is present in the header. Implementations parse configured suppressions and answer match queries.

## Dependencies
Depends on `sanitizer_common/sanitizer_stacktrace.h` for `StackTrace`.

## Integration Points
Used by runtime initialization and assertion/violation filtering. The suppression check names themselves are supplied by `rtsan_checks.inc`.

## Risks
Callers pass raw function-name pointers and stack traces; null or unsymbolizable data limits suppression matching. Queries must be safe when no suppression file is configured, which the implementation handles by checking a null context.

## Test/Build Signals
Runtime builds validate the header. Suppression behavior should be covered by tests or manual RTSan runs using a suppressions file.

