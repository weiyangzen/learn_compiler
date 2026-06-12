# Research: sources/llvm-project/lldb/test/API/functionalities/thread/step_until/TestStepUntilAPI.py

## Purpose
Test SBThread.StepOverUntil - targeting a line and hitting it. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `TestStepUntilAPI` is the main class and derives from TestBase.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test (lldbutil)`.
- Imports `lldbsuite.test_event.build_exception (BuildError)`.
- Assigned module/test variables: `NO_DEBUG_INFO_TESTCASE`, `SHARED_BUILD_TESTCASE`, `addr`, `call_me`, `foo`, `foo_addr`, `found_after`, `found_before`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `runCmd` as part of the LLDB command/API flow
- uses `run_to_source_breakpoint` as part of the LLDB command/API flow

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
- Decorators/signals: `skipIf(oslist=lldbplatformutil.getDarwinOSTriples() + ['windows'])`; `skipIf(archs=no_match(['x86_64', 'aarch64']))`; `skipIf(compiler=no_match(['clang']))`; `skipIf(oslist=lldbplatformutil.getDarwinOSTriples() + ['windows'])`; `skipIf(archs=no_match(['x86_64', 'aarch64']))`; `skipIf(compiler=no_match(['clang']))`; `skipIf(oslist=lldbplatformutil.getDarwinOSTriples() + ['windows'])`; `skipIf(archs=no_match(['x86_64', 'aarch64']))`; `skipIf(compiler=no_match(['clang']))`.
- Observable LLDB/test APIs include `FindFunctions`, `GetBaseAddress`, `GetCString`, `GetLine`, `GetLineEntry`, `GetLoadAddress`, `GetRanges`, `GetStartAddress`, `SBFileSpec`, `SBLaunchInfo`, `StepOverUntil`, `_assertDiscontinuity`, `_build_dict_for_discontinuity`, `_do_until`, `assertEqual`, `assertIn`, `assertSuccess`, `assertTrue`.
