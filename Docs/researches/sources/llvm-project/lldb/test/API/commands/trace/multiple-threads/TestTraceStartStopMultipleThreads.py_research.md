# Research: sources/llvm-project/lldb/test/API/commands/trace/multiple-threads/TestTraceStartStopMultipleThreads.py

## Purpose
LLDB Intel PT trace API test covering the `TestTraceStartStopMultipleThreads` command surface and its error/output behavior.

## Important APIs/Data Structures
Python test/module symbols: TestTraceStartStopMultipleThreads, testStartMultipleLiveThreads, testStartMultipleLiveThreadsWithStops, testStartMultipleLiveThreadsWithThreadStartAll, testStartMultipleLiveThreadsWithSmallTotalLimit, testStartPerCpuSession. LLDB commands exercised include: b main; b 6; b 11; r; continue; thread trace dump instructions; thread trace dump instructions 2; thread trace stop all; thread trace dump instructions 3; thread trace dump instructions 1.
- LLDB command anchors: `b main`, `b 6`, `b 11`, `r`, `continue`, `thread trace dump instructions`, `thread trace dump instructions 2`, `thread trace stop all`, `thread trace dump instructions 3`, `thread trace dump instructions 1`, `thread trace start all`, `c`.

## Control Flow
The LLDB test harness builds or loads the fixture, drives debugger commands through `self.expect`, `self.runCmd`, direct SB API calls, or trace helper methods, then checks output substrings, errors, JSON metrics, stop reasons, or API state.

## Dependencies
lldb, json, intelpt_testcase, lldbsuite.test.lldbtest, lldbsuite.test, lldbsuite.test.decorators.

## Integration Points
Integrated by LLDB dotest discovery as part of LLDB Intel PT trace command tests; it depends on adjacent fixtures and shared `lldbsuite`/trace-test helpers rather than standalone execution.

## Risks
- Tests assert exact command substrings, JSON keys, counts, or diagnostics, so LLDB output/schema wording changes require coordinated updates.
- Intel PT tests are hardware/plugin gated and may skip or fail differently across hosts.
- Threaded tests depend on target thread support and scheduler timing.

## Test and Build Signals
- Primary signal is the LLDB API test itself passing under dotest.
- Command assertions cover b main, b 6, b 11, r, continue, thread trace dump instructions.
- Decorators encode platform or capability skip/xfail behavior.
