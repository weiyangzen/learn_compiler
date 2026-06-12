# Research: sources/llvm-project/lldb/test/API/commands/trace/TestTraceLoad.py

## Purpose
LLDB Intel PT trace API test covering the `TestTraceLoad` command surface and its error/output behavior.

## Important APIs/Data Structures
Python test/module symbols: TestTraceLoad, testLoadMultiCoreTrace, testLoadCompactMultiCoreTrace, testLoadMultiCoreTraceWithStringNumbers, testLoadMultiCoreTraceWithMissingThreads, testLoadTrace, testLoadInvalidTraces, testLoadTraceCursor, assertCurrentTraceCursorItemEqual, testLoadKernelTrace, testLoadInvalidKernelTrace. LLDB commands exercised include: thread trace dump instructions 2 -t; thread trace dump instructions 3 -t; thread trace dump info --json; continuousExecutions; thread trace dump info 2 --json; trace synchronization point; thread trace dump info 2; thread info; thread list; thread trace dump info.
- LLDB command anchors: `thread trace dump instructions 2 -t`, `thread trace dump instructions 3 -t`, `thread trace dump info --json`, `continuousExecutions`, `thread trace dump info 2 --json`, `trace synchronization point`, `thread trace dump info 2`, `thread info`, `thread list`, `thread trace dump info`, `cpuInfo`, `image list`.

## Control Flow
The LLDB test harness builds or loads the fixture, drives debugger commands through `self.expect`, `self.runCmd`, direct SB API calls, or trace helper methods, then checks output substrings, errors, JSON metrics, stop reasons, or API state.

## Dependencies
lldb, intelpt_testcase, lldbsuite.test.lldbtest, lldbsuite.test, lldbsuite.test.decorators.

## Integration Points
Integrated by LLDB dotest discovery as part of LLDB Intel PT trace command tests; it depends on adjacent fixtures and shared `lldbsuite`/trace-test helpers rather than standalone execution.

## Risks
- Tests assert exact command substrings, JSON keys, counts, or diagnostics, so LLDB output/schema wording changes require coordinated updates.
- Intel PT tests are hardware/plugin gated and may skip or fail differently across hosts.

## Test and Build Signals
- Primary signal is the LLDB API test itself passing under dotest.
- Command assertions cover thread trace dump instructions 2 -t, thread trace dump instructions 3 -t, thread trace dump info --json, continuousExecutions, thread trace dump info 2 --json, trace synchronization point.
