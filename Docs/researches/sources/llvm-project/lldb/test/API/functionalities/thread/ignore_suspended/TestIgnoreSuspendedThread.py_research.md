# Research: sources/llvm-project/lldb/test/API/functionalities/thread/ignore_suspended/TestIgnoreSuspendedThread.py

## Purpose
LLDB API test/helper module for TestIgnoreSuspendedThread. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `IgnoreSuspendedThreadTestCase` is the main class and derives from TestBase.
- Imports `lldb`.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test.lldbutil`.
- Assigned module/test variables: `NO_DEBUG_INFO_TESTCASE`, `bp1_id`, `bp2_id`, `bp3_id`, `break_id`, `process`, `stopped_thread`, `stopped_threads`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `runCmd` as part of the LLDB command/API flow
- uses `run_break_set_by_file_and_line` as part of the LLDB command/API flow

## Dependencies
- Depends on `lldb` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.decorators (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.lldbtest (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.lldbutil` from the LLDB test harness or Python runtime.

## Integration Points
- Integrated through LLDB's API test discovery as a `TestBase`-style test case.
- Coordinates with same-directory build fixtures and source markers when the test calls `self.build()` or breakpoint helpers.
- Uses LLDB SB APIs and lldbsuite decorators to bind expected behavior to target platform capabilities.

## Risks
- platform decorators encode known skips, flaky expectations, or architecture limitations that affect signal value
- thread scheduling, signal delivery, and stop-reason ordering can make regressions timing-dependent

## Test and Build Signals
- Decorators/signals: `skipIfTargetDoesNotSupportThreads()`.
- Observable LLDB/test APIs include `FindBreakpointByID`, `GetProcess`, `GetState`, `GetStopReasonDataAtIndex`, `GetThreadID`, `Resume`, `SetAutoContinue`, `Suspend`, `TraceOn`, `assertEqual`, `assertIsNotNone`, `build`, `get_one_thread_stopped_at_breakpoint_id`, `get_stopped_threads`, `line_number`, `print`, `printThreadsStoppedByBreakpoint`, `runCmd`.
