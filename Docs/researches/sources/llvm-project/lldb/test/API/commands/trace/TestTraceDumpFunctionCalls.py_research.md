# Research: sources/llvm-project/lldb/test/API/commands/trace/TestTraceDumpFunctionCalls.py

## Purpose
LLDB Intel PT trace API test covering the `TestTraceDumpFunctionCalls` command surface and its error/output behavior.

## Important APIs/Data Structures
Python test/module symbols: TestTraceDumpInfo, testDumpSimpleFunctionCalls, testFunctionCallsWithErrors, testInlineFunctionCalls, testIncompleteInlineFunctionCalls, testMultifileFunctionCalls. LLDB commands exercised include: trace load -v ; thread trace dump function-calls 2; thread trace dump function-calls 1 -j; thread trace dump function-calls 1 -J; thread trace dump function-calls 1; thread #1: tid = 3842849

[call tree #0]
a.out`main + 4 at main.cpp:2 to 4:0  [3, 26]; thread trace dump function-calls 2 -J; thread trace dump function-calls 3; thread trace dump function-calls 3 -J; file .
- LLDB command anchors: `trace load -v `, `thread trace dump function-calls 2`, `thread trace dump function-calls 1 -j`, `thread trace dump function-calls 1 -J`, `thread trace dump function-calls 1`, `thread #1: tid = 3842849

[call tree #0]
a.out`main + 4 at main.cpp:2 to 4:0  [3, 26]`, `thread trace dump function-calls 2 -J`, `thread trace dump function-calls 3`, `thread trace dump function-calls 3 -J`, `file `, `b main`, `b 17`.

## Control Flow
The LLDB test harness builds or loads the fixture, drives debugger commands through `self.expect`, `self.runCmd`, direct SB API calls, or trace helper methods, then checks output substrings, errors, JSON metrics, stop reasons, or API state.

## Dependencies
intelpt_testcase, lldbsuite.test.lldbtest, lldbsuite.test.decorators.

## Integration Points
Integrated by LLDB dotest discovery as part of LLDB Intel PT trace command tests; it depends on adjacent fixtures and shared `lldbsuite`/trace-test helpers rather than standalone execution.

## Risks
- Tests assert exact command substrings, JSON keys, counts, or diagnostics, so LLDB output/schema wording changes require coordinated updates.
- Intel PT tests are hardware/plugin gated and may skip or fail differently across hosts.

## Test and Build Signals
- Primary signal is the LLDB API test itself passing under dotest.
- Command assertions cover trace load -v , thread trace dump function-calls 2, thread trace dump function-calls 1 -j, thread trace dump function-calls 1 -J, thread trace dump function-calls 1, thread #1: tid = 3842849

[call tree #0]
a.out`main + 4 at main.cpp:2 to 4:0  [3, 26].
- Decorators encode platform or capability skip/xfail behavior.
