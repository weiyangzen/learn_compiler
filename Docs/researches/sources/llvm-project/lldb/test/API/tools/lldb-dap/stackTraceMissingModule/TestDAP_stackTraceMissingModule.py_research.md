# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stackTraceMissingModule/TestDAP_stackTraceMissingModule.py

## Purpose
Tests stackTrace output for executable code copied into anonymous memory where no backing module exists.

## Important APIs/Data Structures
Classes: `TestDAP_stackTraceMissingModule` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_missingModule`.
Key harness calls: `build_and_launch`, `continue_to_next_stop`, `get_stackFrames`, `request_evaluate`, `set_source_breakpoints`.
Decorators/constraints: `@skipUnlessPlatform(['linux'])`.

## Control Flow
Test methods `test_missingModule` drive setup/build, packet or DAP requests, and assertions. 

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
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
