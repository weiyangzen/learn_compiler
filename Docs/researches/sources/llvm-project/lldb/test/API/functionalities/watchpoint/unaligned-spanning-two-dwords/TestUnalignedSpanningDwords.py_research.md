# Research: sources/llvm-project/lldb/test/API/functionalities/watchpoint/unaligned-spanning-two-dwords/TestUnalignedSpanningDwords.py

## Purpose
Test a watchpoint that is handled by two hardware watchpoint registers. The file is a Python LLDB API test or helper in the requested subset, so its role is to drive a focused debugger scenario rather than implement production compiler logic.

## Important APIs/Data Structures
- `UnalignedWatchpointTestCase` is the main class and derives from TestBase.
- Imports `lldb`.
- Imports `lldbsuite.test.decorators (*)`.
- Imports `lldbsuite.test.lldbtest (*)`.
- Imports `lldbsuite.test (lldbutil)`.
- Assigned module/test variables: `NO_DEBUG_INFO_TESTCASE`, `a_bytebuf_6`, `a_bytebuf_6_addr`, `err`, `frame`, `thread`, `wp`, `wp_num`.

## Control Flow
- builds the inferior with `self.build()` before exercising debugger behavior
- uses `run_to_source_breakpoint` as part of the LLDB command/API flow
- uses `StepOver` as part of the LLDB command/API flow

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
- watchpoint behavior is hardware- and platform-sensitive
- thread scheduling, signal delivery, and stop-reason ordering can make regressions timing-dependent

## Test and Build Signals
- Decorators/signals: `skipIf(archs=no_match(['arm64', 'arm64e', 'aarch64']))`; `skipUnlessDarwin`.
- Observable LLDB/test APIs include `Continue`, `GetAddress`, `GetFrameAtIndex`, `GetLoadAddress`, `GetSelectedThread`, `GetState`, `GetStopReason`, `GetStopReasonDataAtIndex`, `GetStopReasonDataCount`, `GetValueForVariablePath`, `GetWatchAddress`, `GetWatchSize`, `IsEnabled`, `SBError`, `SBFileSpec`, `SBWatchpointOptions`, `SetWatchpointTypeWrite`, `StepOver`.
