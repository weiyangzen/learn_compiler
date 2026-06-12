# Research: sources/llvm-project/lldb/test/API/functionalities/thread/step_until/TestStepUntil.py

## Purpose
Test thread step until - targeting one line and hitting it. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `StepUntilTestCase` is the main class and derives from TestBase.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test (lldbutil)`.
- Imports `lldbsuite.test_event.build_exception (BuildError)`.
- Assigned module/test variables: `SHARED_BUILD_TESTCASE`, `break_before`, `cmd_interp`, `cmd_line`, `exe`, `frame`, `line`, `main_source_spec`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `expect` as part of the LLDB command/API flow
- uses `run_to_source_breakpoint` as part of the LLDB command/API flow
- uses `CreateTarget` as part of the LLDB command/API flow
- uses `LaunchSimple` as part of the LLDB command/API flow

## Dependencies
- Depends on `lldbsuite.test.decorators (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.lldbtest (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test (lldbutil)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test_event.build_exception (BuildError)` from the LLDB test harness or Python runtime.

## Integration Points
- Integrated through LLDB's API test discovery as a `TestBase`-style test case.
- Coordinates with same-directory build fixtures and source markers when the test calls `self.build()` or breakpoint helpers.
- Uses LLDB SB APIs and lldbsuite decorators to bind expected behavior to target platform capabilities.

## Risks
- platform decorators encode known skips, flaky expectations, or architecture limitations that affect signal value
- thread scheduling, signal delivery, and stop-reason ordering can make regressions timing-dependent

## Test and Build Signals
- Decorators/signals: `no_debug_info_test`; `no_debug_info_test`; `skipIf(oslist=lldbplatformutil.getDarwinOSTriples() + ['windows'])`; `skipIf(archs=no_match(['x86_64', 'aarch64']))`; `skipIf(compiler=no_match(['clang']))`.
- Observable LLDB/test APIs include `BreakpointCreateBySourceRegex`, `CreateTarget`, `GetCommandInterpreter`, `GetError`, `GetLine`, `GetLineEntry`, `HandleCommand`, `LaunchSimple`, `SBCommandReturnObject`, `SBFileSpec`, `Succeeded`, `_build_dict_for_discontinuity`, `_common_setup`, `assertEqual`, `assertTrue`, `build`, `dict`, `do_until`.
- Marked as not requiring debug info via `no_debug_info_test`.
