# Research: sources/llvm-project/lldb/test/API/functionalities/thread/crash_during_step/TestCrashDuringStep.py

## Purpose
Test thread creation during step-inst handling. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `CrashDuringStepTestCase` is the main class and derives from TestBase.
- Imports `lldb`.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test (lldbutil)`.
- Assigned module/test variables: `exe`, `process`, `target`, `thread`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `run_break_set_by_file_and_line` as part of the LLDB command/API flow
- uses `CreateTarget` as part of the LLDB command/API flow
- uses `LaunchSimple` as part of the LLDB command/API flow
- uses `StepInstruction` as part of the LLDB command/API flow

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
- Decorators/signals: `expectedFailureAll(triple=re.compile('^mips'))`; `skipIf(oslist=['windows'], archs=['aarch64'])`.
- Observable LLDB/test APIs include `CreateTarget`, `GetState`, `IsValid`, `Kill`, `LaunchSimple`, `StepInstruction`, `assertEqual`, `assertTrue`, `build`, `compile`, `expectedFailureAll`, `getBuildArtifact`, `get_process_working_directory`, `get_stopped_thread`, `is_thread_crashed`, `line_number`, `run_break_set_by_file_and_line`, `setUp`.
