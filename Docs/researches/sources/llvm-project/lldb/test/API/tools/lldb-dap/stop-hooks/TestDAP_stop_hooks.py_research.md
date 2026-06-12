# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stop-hooks/TestDAP_stop_hooks.py

## Purpose
Verifies LLDB stop hooks configured before launch interact correctly with function breakpoints under lldb-dap.

## Important APIs/Data Structures
Classes: `TestDAP_stop_hooks` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_stop_hooks_before_run`.
Key harness calls: `build_and_launch`, `continue_to_breakpoints`, `continue_to_exit`, `set_function_breakpoints`.

## Control Flow
Test methods `test_stop_hooks_before_run` drive setup/build, packet or DAP requests, and assertions. 

## Dependencies
- `lldbdap_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Line-number and breakpoint-comment assertions are brittle under fixture edits.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
