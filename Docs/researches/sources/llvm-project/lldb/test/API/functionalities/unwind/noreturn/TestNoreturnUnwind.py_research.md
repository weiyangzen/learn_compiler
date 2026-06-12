# Research: sources/llvm-project/lldb/test/API/functionalities/unwind/noreturn/TestNoreturnUnwind.py

## Purpose
Test that we can backtrace correctly with 'noreturn' functions on the stack The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `NoreturnUnwind` is the main class and derives from TestBase.
- Imports `lldb`.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test (lldbutil)`.
- Assigned module/test variables: `abort_frame_number`, `exe`, `func_a_frame_number`, `func_c_frame_number`, `main_frame_number`, `process`, `target`, `thread`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `CreateTarget` as part of the LLDB command/API flow
- uses `LaunchSimple` as part of the LLDB command/API flow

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
- Decorators/signals: `skipIfWindows`; `skipIf(compiler='clang', archs=['arm$'], oslist=['linux'])`; `expectedFailureAll(bugnumber='llvm.org/pr33452', triple='^mips')`.
- Observable LLDB/test APIs include `CreateTarget`, `GetFrameAtIndex`, `GetFrameID`, `GetFunctionName`, `GetState`, `GetThreadAtIndex`, `LaunchSimple`, `TraceOn`, `assertTrue`, `build`, `expectedFailureAll`, `fail`, `getBuildArtifact`, `get_process_working_directory`, `len`, `print`, `setTearDownCleanup`, `skipIf`.
