# Research: sources/llvm-project/lldb/test/API/functionalities/unwind/cortex-m-exception/TestCortexMExceptionUnwind.py

## Purpose
Test that we can backtrace correctly through an ARM Cortex-M Exception return stack The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `TestCortexMExceptionUnwind` is the main class and derives from TestBase.
- Imports `lldb`.
- Imports `json`.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test (lldbutil)`.
- Assigned module/test variables: `NO_DEBUG_INFO_TESTCASE`, `core`, `exe`, `exe_json`, `exe_uuid`, `process`, `stackframe_names`, `target`.

## Control Flow
- uses `runCmd` as part of the LLDB command/API flow
- uses `CreateTarget` as part of the LLDB command/API flow
- uses `LoadCore` as part of the LLDB command/API flow

## Dependencies
- Depends on `lldb` from the LLDB test harness or Python runtime.
- Depends on `json` from the LLDB test harness or Python runtime.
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
- Decorators/signals: `skipIfLLVMTargetMissing('ARM')`.
- Observable LLDB/test APIs include `AddModule`, `CreateTarget`, `GetFrameAtIndex`, `GetName`, `GetNumFrames`, `GetSymbol`, `GetThreadAtIndex`, `IsValid`, `LoadCore`, `TraceOn`, `assertEqual`, `assertTrue`, `enumerate`, `getBuildArtifact`, `load`, `open`, `runCmd`, `skipIfLLVMTargetMissing`.
