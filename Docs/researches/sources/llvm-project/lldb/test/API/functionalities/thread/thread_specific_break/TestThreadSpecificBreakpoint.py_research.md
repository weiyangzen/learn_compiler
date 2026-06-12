# Research: sources/llvm-project/lldb/test/API/functionalities/thread/thread_specific_break/TestThreadSpecificBreakpoint.py

## Purpose
Test that we obey thread conditioned breakpoints. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `ThreadSpecificBreakTestCase` is the main class and derives from TestBase.
- Imports `lldb`.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test (lldbutil)`.
- Assigned module/test variables: `NO_DEBUG_INFO_TESTCASE`, `bp_id`, `id`, `main_source_spec`, `next_stop_state`, `stopped_threads`, `thread_breakpoint`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `runCmd` as part of the LLDB command/API flow
- uses `run_to_source_breakpoint` as part of the LLDB command/API flow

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
- Decorators/signals: `skipIfTargetDoesNotSupportThreads()`; `add_test_categories(['pyapi'])`; `expectedFailureAll(oslist=['ios', 'watchos', 'tvos', 'bridgeos'], archs=['armv7', 'armv7k'], bugnumber='rdar://problem/34563920')`; `skipIf(oslist=['windows'], archs=['aarch64'])`; `skipUnlessDarwin`; `expectedFailureAll(oslist=['ios', 'watchos', 'tvos', 'bridgeos'], archs=['armv7', 'armv7k'], bugnumber='rdar://problem/34563920')`; `expectedFailureAll(oslist=['ios', 'watchos', 'tvos', 'bridgeos'], archs=['armv7', 'armv7k'], bugnumber='rdar://problem/34563920')`; `skipIf(oslist=['windows'], archs=['aarch64'])`.
- Observable LLDB/test APIs include `BreakpointCreateBySourceRegex`, `Continue`, `GetID`, `GetNumLocations`, `GetState`, `GetThreadID`, `SBFileSpec`, `SetThreadID`, `SetThreadName`, `add_test_categories`, `assertEqual`, `assertGreater`, `build`, `do_test`, `expectedFailureAll`, `format`, `get_threads_stopped_at_breakpoint`, `len`.
