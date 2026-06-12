# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/threads/TestDAP_threads.py

## Purpose
Validates DAP thread listing, selected stopped thread, continue behavior, and custom thread format strings.

## Important APIs/Data Structures
Classes: `TestDAP_threads` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_correct_thread, test_thread_format`.
Key harness calls: `build_and_launch`, `continue_to_breakpoints`, `get_threads`, `request_continue`, `set_source_breakpoints`.

## Control Flow
Test methods `test_correct_thread, test_thread_format` drive setup/build, packet or DAP requests, and assertions. 

## Dependencies
- `lldbdap_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Line-number and breakpoint-comment assertions are brittle under fixture edits. Thread scheduling may affect event order or selected thread assertions.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
