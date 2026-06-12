# Research: sources/llvm-project/compiler-rt/lib/rtsan/tests/rtsan_test_assertions.cpp

## Purpose
Unit-tests the core `ExpectNotRealtime` assertion helper independently from full interceptor behavior.

## Important APIs/Data Structures
Defines fixture `TestRtsanAssertions`, helper `ExpectViolationAction`, a gMock `MockFunction` callback, local `Context` instances, and `DiagnosticsInfo` passed to `ExpectNotRealtime`.

## Control Flow
The fixture ensures RTSan initialization. Each test creates a context, optionally pushes realtime and/or bypass state, installs an expectation for whether the violation callback should be invoked, and calls `ExpectNotRealtime`.

## Dependencies
Depends on `rtsan_test_utilities.h`, `rtsan/rtsan_assertions.h`, sanitizer stacktrace declarations, gMock, and RTSan initialization.

## Integration Points
Built as part of non-instrumented RTSan unit tests so it can call runtime internals directly without requiring compiler-inserted realtime annotations.

## Risks
The tests use an empty `DiagnosticsInfo`; because no violation occurs in two cases and the callback is mocked in the violation case, this avoids checking real diagnostics/suppression behavior. It does not cover function or stack suppressions.

## Test/Build Signals
Passing tests confirm that non-realtime contexts do not report, realtime contexts do report, and bypassed realtime contexts do not report.

