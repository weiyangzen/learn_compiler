# Research: sources/llvm-project/lldb/test/API/functionalities/tsan/basic/TestTsanBasic.py

## Purpose
LLDB API test/helper module for TestTsanBasic. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `TsanBasicTestCase` is the main class and derives from TestBase.
- Imports `lldb`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbutil`.
- Imports `json`.
- Assigned module/test variables: `backtraces`, `data`, `exe`, `found`, `frame`, `json_line`, `output_lines`, `process`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `runCmd` as part of the LLDB command/API flow
- uses `expect` as part of the LLDB command/API flow

## Dependencies
- Depends on `lldb` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.lldbtest (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.decorators (*)` from the LLDB test harness or Python runtime.
- Depends on `lldbsuite.test.lldbutil` from the LLDB test harness or Python runtime.
- Depends on `json` from the LLDB test harness or Python runtime.

## Integration Points
- Integrated through LLDB's API test discovery as a `TestBase`-style test case.
- Coordinates with same-directory build fixtures and source markers when the test calls `self.build()` or breakpoint helpers.
- Uses LLDB SB APIs and lldbsuite decorators to bind expected behavior to target platform capabilities.

## Risks
- platform decorators encode known skips, flaky expectations, or architecture limitations that affect signal value
- thread scheduling, signal delivery, and stop-reason ordering can make regressions timing-dependent
- sanitizer availability and runtime diagnostics vary across hosts

## Test and Build Signals
- Decorators/signals: `expectedFailureAll(oslist=['linux'], bugnumber='non-core functionality, need to reenable and fix later (DES 2014.11.07)')`; `expectedFailureNetBSD`; `skipIfFreeBSD`; `skipIfRemote`; `skipUnlessThreadSanitizer`; `no_debug_info_test`.
- Observable LLDB/test APIs include `GetFileSpec`, `GetFilename`, `GetFrameAtIndex`, `GetFunctionName`, `GetLine`, `GetLineEntry`, `GetNumFrames`, `GetOutput`, `GetSelectedFrame`, `GetSelectedTarget`, `GetSelectedThread`, `GetSize`, `GetStopReason`, `GetStopReasonExtendedBacktraces`, `GetThreadAtIndex`, `assertEqual`, `assertGreaterEqual`, `assertIn`.
- Marked as not requiring debug info via `no_debug_info_test`.
