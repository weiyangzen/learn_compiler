# Research: sources/llvm-project/lldb/test/API/functionalities/tsan/thread_leak/TestTsanThreadLeak.py

## Purpose
LLDB API test/helper module for TestTsanThreadLeak. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `TsanThreadLeakTestCase` is the main class and derives from TestBase.
- Imports `lldb`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbutil`.
- Assigned module/test variables: `exe`, `stop_reason`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `runCmd` as part of the LLDB command/API flow
- uses `expect` as part of the LLDB command/API flow

## Dependencies
- Depends on `lldb` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.lldbtest (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.decorators (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.lldbutil` from the LLDB test harness or Python runtime.

## Integration Points
- Integrated through LLDB's API test discovery as a `TestBase`-style test case.
- Coordinates with same-directory build fixtures and source markers when the test calls `self.build()` or breakpoint helpers.
- Uses LLDB SB APIs and lldbsuite decorators to bind expected behavior to target platform capabilities.

## Risks
- platform decorators encode known skips, flaky expectations, or architecture limitations that affect signal value
- thread scheduling, signal delivery, and stop-reason ordering can make regressions timing-dependent
- sanitizer availability and runtime diagnostics vary across hosts

## Test and Build Signals
- Decorators/signals: `expectedFailureNetBSD`; `skipIfFreeBSD`; `skipIfRemote`; `skipUnlessThreadSanitizer`.
- Observable LLDB/test APIs include `GetSelectedTarget`, `GetSelectedThread`, `GetStopReason`, `assertEqual`, `build`, `expect`, `getBuildArtifact`, `runCmd`, `tsan_tests`.
