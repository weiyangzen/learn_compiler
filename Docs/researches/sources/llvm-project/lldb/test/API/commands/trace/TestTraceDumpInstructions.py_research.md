# Research: sources/llvm-project/lldb/test/API/commands/trace/TestTraceDumpInstructions.py

## Purpose
LLDB Intel PT trace API test covering the `TestTraceDumpInstructions` command surface and its error/output behavior.

## Important APIs/Data Structures
Python test/module symbols: TestTraceDumpInstructions, testErrorMessages, testRawDumpInstructionsInJSON, testRawDumpInstructionsInJSONToFile, testRawDumpInstructions, testDumpFullInstructionsWithMultipleThreads, testInvalidBounds, testWrongImage, testWrongCPU, testMultiFileTraceWithMissingModuleInJSON, testMultiFileTraceWithMissingModule. LLDB commands exercised include: thread trace dump instructions; target create ; b main; run; trace load -v ; thread trace dump instructions --raw --count 5 --forwards --json; thread trace dump instructions --raw --count 5 --forwards --pretty-json; thread trace dump instructions --raw --count 5 --forwards --pretty-json --file ; r; thread trace dump instructions --raw --count 21 --forwards.
- LLDB command anchors: `thread trace dump instructions`, `target create `, `b main`, `run`, `trace load -v `, `thread trace dump instructions --raw --count 5 --forwards --json`, `thread trace dump instructions --raw --count 5 --forwards --pretty-json`, `thread trace dump instructions --raw --count 5 --forwards --pretty-json --file `, `r`, `thread trace dump instructions --raw --count 21 --forwards`, `thread trace dump instructions --count 5 --skip 6 --raw --forwards`, `thread trace dump instructions --count 5 --skip 6 --raw`.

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
- Command assertions cover thread trace dump instructions, target create , b main, run, trace load -v , thread trace dump instructions --raw --count 5 --forwards --json.
