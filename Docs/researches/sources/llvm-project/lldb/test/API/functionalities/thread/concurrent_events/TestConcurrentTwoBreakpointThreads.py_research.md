# Research: sources/llvm-project/lldb/test/API/functionalities/thread/concurrent_events/TestConcurrentTwoBreakpointThreads.py

## Purpose
Test two threads that trigger a breakpoint. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `ConcurrentTwoBreakpointThreads` is the main class and derives from ConcurrentEventsBase.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.concurrent_base (ConcurrentEventsBase)`.
- Imports `lldbsuite.test.lldbtest (TestBase)`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- delegates concurrent event orchestration to `do_thread_actions(num_breakpoint_threads=2)`

## Dependencies
- Depends on `lldbsuite.test.decorators (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.concurrent_base (ConcurrentEventsBase)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.lldbtest (TestBase)` from the LLDB test harness or Python runtime.

## Integration Points
- Integrated through LLDB's API test discovery as a `TestBase`-style test case.
- Coordinates with same-directory build fixtures and source markers when the test calls `self.build()` or breakpoint helpers.
- Uses LLDB SB APIs and lldbsuite decorators to bind expected behavior to target platform capabilities.

## Risks
- platform decorators encode known skips, flaky expectations, or architecture limitations that affect signal value
- thread scheduling, signal delivery, and stop-reason ordering can make regressions timing-dependent

## Test and Build Signals
- Decorators/signals: `skipIfTargetDoesNotSupportThreads()`; `skipIfWindows`; `skipIf(triple='^mips')`; `expectedFailureAll(archs=['aarch64'], oslist=['freebsd'], bugnumber='llvm.org/pr49433')`.
- Observable LLDB/test APIs include `build`, `do_thread_actions`, `expectedFailureAll`, `skipIf`, `skipIfTargetDoesNotSupportThreads`.
