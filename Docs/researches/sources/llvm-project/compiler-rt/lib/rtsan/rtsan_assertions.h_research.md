# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_assertions.h

## Purpose
Provides the central realtime-safety assertion helper used by interceptors and runtime notification paths.

## Important APIs/Data Structures
Defines template `ExpectNotRealtime(Context &, const DiagnosticsInfo &, OnViolationAction &&)`. It uses `Context`, `ScopedBypass`, `DiagnosticsInfo`, `BufferedStackTrace`, suppression helpers, and stats counters.

## Control Flow
The helper checks that RTSan is initialized, then only proceeds when the current context is realtime and not bypassed. It enters a scoped bypass to avoid recursive reports, checks function-name suppressions, unwinds a stack using the fatal-unwind common flag, checks stack suppressions, and invokes the supplied violation callback when no suppression applies.

## Dependencies
Depends on `rtsan.h`, `rtsan_context.h`, `rtsan_diagnostics.h`, `rtsan_stats.h`, `rtsan_suppressions.h`, and sanitizer_common stacktrace support.

## Integration Points
`rtsan.cpp` passes `OnViolation` to this template from `__rtsan_notify_intercepted_call` and `__rtsan_notify_blocking_call`. Tests call it directly with a mock callback to validate context and bypass behavior.

## Risks
Template code is header-only, so behavior changes affect all users at compile time. It assumes `DiagnosticsInfo` contains valid function name and PC/BP for suppression and unwinding. Suppression checks themselves can call complex runtime services, which is why `ScopedBypass` is essential.

## Test/Build Signals
`rtsan_test_assertions.cpp` verifies callback invocation for non-realtime, realtime, and bypassed contexts. Functional/interceptor tests indirectly validate stack unwind and suppression-safe reporting paths.

