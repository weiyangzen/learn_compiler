# Research: sources/llvm-project/compiler-rt/lib/rtsan/tests/rtsan_test_utilities.h

## Purpose
Provides shared helpers for invoking code in realtime context and asserting RTSan death/survival in tests.

## Important APIs/Data Structures
Defines template helpers `RealtimeInvoke`, `ExpectRealtimeDeath`, and `ExpectNonRealtimeSurvival`. Uses `__rtsan_realtime_enter`, `__rtsan_realtime_exit`, gMock `EXPECT_EXIT`, `ExitedWithCode`, and optional intercepted method name matching.

## Control Flow
`RealtimeInvoke` brackets a callable with realtime enter/exit. `ExpectRealtimeDeath` constructs an optional regex for RTSan unsafe-library-call output and expects the realtime invocation to exit with code 43. `ExpectNonRealtimeSurvival` simply executes the callable without realtime state.

## Dependencies
Depends on `rtsan.h`, gMock, and the RTSan flag default exit code configured in `rtsan_flags.cpp`.

## Integration Points
Included by functional, interceptor, assertion, and context tests. It is the common test contract for death behavior.

## Risks
If `halt_on_error`, exit code, or diagnostic text changes, many tests using this helper will fail. `RealtimeInvoke` does not use RAII, so if a callable throws without process death, realtime exit would be skipped.

## Test/Build Signals
Successful compilation and broad test use validate the helper. Any change in RTSan death semantics will surface through tests that call `ExpectRealtimeDeath`.

