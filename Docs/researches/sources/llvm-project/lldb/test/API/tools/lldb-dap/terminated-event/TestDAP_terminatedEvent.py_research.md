# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/terminated-event/TestDAP_terminatedEvent.py

## Purpose
Checks terminated-event behavior, including breakpoint stops, shared library involvement, and stripped executable handling.

## Important APIs/Data Structures
Classes: `TestDAP_terminatedEvent` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_terminated_event`.
Key harness calls: `build_and_launch`, `continue_to_breakpoints`, `continue_to_exit`, `set_function_breakpoints`, `set_source_breakpoints`.
Decorators/constraints: `@skipIfWindows`.

## Control Flow
Test methods `test_terminated_event` drive setup/build, packet or DAP requests, and assertions. 

## Dependencies
- `lldbdap_testcase`
- `dap_server`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching
- `json` response parsing/comparison

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Platform-specific behavior is explicitly skipped or constrained, especially on Windows. Line-number and breakpoint-comment assertions are brittle under fixture edits.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
