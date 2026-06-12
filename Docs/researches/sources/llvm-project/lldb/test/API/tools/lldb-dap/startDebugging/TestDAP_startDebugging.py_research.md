# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/startDebugging/TestDAP_startDebugging.py

## Purpose
Validates reverse `startDebugging` requests from debuggee code/evaluate expressions and debugger reuse handling.

## Important APIs/Data Structures
Classes: `TestDAP_startDebugging` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_startDebugging, test_startDebugging_debugger_reuse`.
Key harness calls: `build_and_launch`, `continue_to_exit`, `continue_to_next_stop`, `request_evaluate`, `set_source_breakpoints`.

## Control Flow
Test methods `test_startDebugging, test_startDebugging_debugger_reuse` drive setup/build, packet or DAP requests, and assertions. 

## Dependencies
- `lldbdap_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching
- `json` response parsing/comparison

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Line-number and breakpoint-comment assertions are brittle under fixture edits.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
