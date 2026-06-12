# Research: sources/llvm-project/lldb/test/API/functionalities/unwind/frameless-faulted/TestUnwindFramelessFaulted.py

## Purpose
LLDB API test/helper module for TestUnwindFramelessFaulted. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `TestUnwindFramelessFaulted` is the main class and derives from TestBase.
- Imports `lldbsuite.test.lldbutil`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `shutil`.
- Imports `os`.
- Assigned module/test variables: `NO_DEBUG_INFO_TESTCASE`, `correct_frames`, `frame`, `frame_idx`, `main_frame`, `main_has_bl_ed`, `max_step_count`, `starting_index`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `runCmd` as part of the LLDB command/API flow
- uses `StepInstruction` as part of the LLDB command/API flow

## Dependencies
- Depends on `lldbsuite.test.lldbutil` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.lldbtest (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.decorators (*)` from the LLDB test harness or Python runtime.
- Depends on `shutil` from the LLDB test harness or Python runtime.
- Depends on `os` from the LLDB test harness or Python runtime.

## Integration Points
- Integrated through LLDB's API test discovery as a `TestBase`-style test case.
- Coordinates with same-directory build fixtures and source markers when the test calls `self.build()` or breakpoint helpers.
- Uses LLDB SB APIs and lldbsuite decorators to bind expected behavior to target platform capabilities.

## Risks
- platform decorators encode known skips, flaky expectations, or architecture limitations that affect signal value
- thread scheduling, signal delivery, and stop-reason ordering can make regressions timing-dependent

## Test and Build Signals
- Decorators/signals: `skipIf(oslist=no_match([lldbplatformutil.getDarwinOSTriples()]))`; `skipIf(archs=no_match(['aarch64', 'arm64', 'arm64e']))`; `skipIf(macos_version=['<', '15.0'])`.
- Observable LLDB/test APIs include `GetFrameAtIndex`, `GetPC`, `GetState`, `GetStopReason`, `GetValueAsUnsigned`, `IsValid`, `SetPC`, `StepInstruction`, `TraceOn`, `assertEqual`, `assertTrue`, `build`, `enumerate`, `getDarwinOSTriples`, `no_match`, `print`, `runCmd`, `run_to_name_breakpoint`.
