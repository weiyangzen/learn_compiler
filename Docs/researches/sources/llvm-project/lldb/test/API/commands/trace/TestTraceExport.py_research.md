# Research: sources/llvm-project/lldb/test/API/commands/trace/TestTraceExport.py

## Purpose
LLDB Intel PT trace API test covering the `TestTraceExport` command surface and its error/output behavior.

## Important APIs/Data Structures
Python test/module symbols: TestTraceExport, testErrorMessages, _testHtrBasicSuperBlockPassFullCheck, _testHtrBasicSuperBlockPassSequenceCheck. LLDB commands exercised include: ctf-test.json; thread trace export ctf --file {ctf_test_file}; target create ; b main; run; trace load -v ; trace save; r; b exit; thread trace start.
- LLDB command anchors: `ctf-test.json`, `thread trace export ctf --file {ctf_test_file}`, `target create `, `b main`, `run`, `trace load -v `, `trace save`, `r`, `b exit`, `thread trace start`, `c`.

## Control Flow
The LLDB test harness builds or loads the fixture, drives debugger commands through `self.expect`, `self.runCmd`, direct SB API calls, or trace helper methods, then checks output substrings, errors, JSON metrics, stop reasons, or API state.

## Dependencies
collections, lldb, json, intelpt_testcase, lldbsuite.test.lldbtest, lldbsuite.test, lldbsuite.test.decorators, os.

## Integration Points
Integrated by LLDB dotest discovery as part of LLDB Intel PT trace command tests; it depends on adjacent fixtures and shared `lldbsuite`/trace-test helpers rather than standalone execution.

## Risks
- Tests assert exact command substrings, JSON keys, counts, or diagnostics, so LLDB output/schema wording changes require coordinated updates.
- Intel PT tests are hardware/plugin gated and may skip or fail differently across hosts.

## Test and Build Signals
- Primary signal is the LLDB API test itself passing under dotest.
- Command assertions cover ctf-test.json, thread trace export ctf --file {ctf_test_file}, target create , b main, run, trace load -v .
