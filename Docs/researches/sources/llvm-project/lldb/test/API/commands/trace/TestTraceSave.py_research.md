# Research: sources/llvm-project/lldb/test/API/commands/trace/TestTraceSave.py

## Purpose
LLDB Intel PT trace API test covering the `TestTraceSave` command surface and its error/output behavior.

## Important APIs/Data Structures
Python test/module symbols: TestTraceSave, find, testErrorMessages, testSaveToInvalidDir, testSaveWhenNotLiveTrace, testSaveMultiCpuTrace, checkSessionBundle, testSaveTrace, testSaveKernelTrace. LLDB commands exercised include: trace save; target create ; b main; run; r; thread trace start; trace save ; trace save /; trace load -v ; process trace start --per-cpu-tracing.
- LLDB command anchors: `trace save`, `target create `, `b main`, `run`, `r`, `thread trace start`, `trace save `, `trace save /`, `trace load -v `, `process trace start --per-cpu-tracing`, `b 7`, `cpus`.

## Control Flow
The LLDB test harness builds or loads the fixture, drives debugger commands through `self.expect`, `self.runCmd`, direct SB API calls, or trace helper methods, then checks output substrings, errors, JSON metrics, stop reasons, or API state.

## Dependencies
lldb, json, intelpt_testcase, lldbsuite.test.lldbtest, lldbsuite.test, lldbsuite.test.decorators.

## Integration Points
Integrated by LLDB dotest discovery as part of LLDB Intel PT trace command tests; it depends on adjacent fixtures and shared `lldbsuite`/trace-test helpers rather than standalone execution.

## Risks
- Tests assert exact command substrings, JSON keys, counts, or diagnostics, so LLDB output/schema wording changes require coordinated updates.
- Intel PT tests are hardware/plugin gated and may skip or fail differently across hosts.

## Test and Build Signals
- Primary signal is the LLDB API test itself passing under dotest.
- Command assertions cover trace save, target create , b main, run, r, thread trace start.
- Decorators encode platform or capability skip/xfail behavior.
