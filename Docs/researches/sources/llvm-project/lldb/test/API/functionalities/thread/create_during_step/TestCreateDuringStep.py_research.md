# Research: sources/llvm-project/lldb/test/API/functionalities/thread/create_during_step/TestCreateDuringStep.py

## Purpose
Test thread creation during step-inst handling. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `CreateDuringStepTestCase` is the main class and derives from TestBase.
- Imports `lldb`.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test (lldbutil)`.
- Assigned module/test variables: `current_line`, `exe`, `frame`, `num_threads`, `process`, `stepping_thread`, `stop_reason`, `target`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `runCmd` as part of the LLDB command/API flow

## Dependencies
- Depends on `lldb` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.decorators (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.lldbtest (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test (lldbutil)` from the LLDB test harness or Python runtime.

## Integration Points
- Integrated through LLDB's API test discovery as a `TestBase`-style test case.
- Coordinates with same-directory build fixtures and source markers when the test calls `self.build()` or breakpoint helpers.
- Uses LLDB SB APIs and lldbsuite decorators to bind expected behavior to target platform capabilities.

## Risks
- platform decorators encode known skips, flaky expectations, or architecture limitations that affect signal value
- thread scheduling, signal delivery, and stop-reason ordering can make regressions timing-dependent

## Test and Build Signals
- Decorators/signals: `skipIfTargetDoesNotSupportThreads()`; `expectedFailureAll(oslist=['linux'], bugnumber='llvm.org/pr15824 thread states not properly maintained')`; `expectedFailureAll(oslist=lldbplatformutil.getDarwinOSTriples(), bugnumber='llvm.org/pr15824 thread states not properly maintained, <rdar://problem/28557237>')`; `expectedFailureAll(oslist=['freebsd'], bugnumber='llvm.org/pr18190 thread states not properly maintained')`; `expectedFailureAll(oslist=['windows'], bugnumber='llvm.org/pr24668: Breakpoints not resolved correctly')`; `expectedFailureNetBSD`; `expectedFailureAll(oslist=['linux'], bugnumber='llvm.org/pr15824 thread states not properly maintained')`; `expectedFailureAll(oslist=lldbplatformutil.getDarwinOSTriples(), bugnumber='llvm.org/pr15824 thread states not properly maintained, <rdar://problem/28557237>')`; `expectedFailureAll(oslist=['freebsd'], bugnumber='llvm.org/pr18190 thread states not properly maintained')`; `expectedFailureAll(oslist=['windows'], bugnumber='llvm.org/pr24668: Breakpoints not resolved correctly')`; ... .
- Observable LLDB/test APIs include `BreakpointCreateByLocation`, `GetFrameAtIndex`, `GetLine`, `GetLineEntry`, `GetNumThreads`, `GetProcess`, `GetSelectedTarget`, `GetSelectedThread`, `GetState`, `GetStopReason`, `GetThreadAtIndex`, `IsValid`, `SetSelectedThread`, `assertEqual`, `assertGreaterEqual`, `assertLessEqual`, `assertStopReason`, `assertTrue`.
