# Research: sources/llvm-project/lldb/test/API/commands/trace/TestTraceStartStop.py

## Purpose
LLDB Intel PT trace API test covering the `TestTraceStartStop` command surface and its error/output behavior.

## Important APIs/Data Structures
Python test/module symbols: TestTraceStartStop, expectGenericHelpMessageForStartCommand, testStartStopSessionFileThreads, testStartWithNoProcess, testStartSessionWithWrongSize, testStartSessionWithSizeDeclarationInUnits, testSBAPIHelp, testStoppingAThread, testStartStopLiveThreads. LLDB commands exercised include: trace load -v ; file ; b main; r; thread trace start; thread trace dump instructions; process trace stop; trace start; thread trace stop; thread trace start 1 --size 4096.
- LLDB command anchors: `trace load -v `, `file `, `b main`, `r`, `thread trace start`, `thread trace dump instructions`, `process trace stop`, `trace start`, `thread trace stop`, `thread trace start 1 --size 4096`, `thread trace dump instructions -f`, `thread #1: tid = .*
  a.out`main \+ 4 at main.cpp:2
    2: {ADDRESS_REGEX}    movl`.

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
- Command assertions cover trace load -v , file , b main, r, thread trace start, thread trace dump instructions.
- Decorators encode platform or capability skip/xfail behavior.
