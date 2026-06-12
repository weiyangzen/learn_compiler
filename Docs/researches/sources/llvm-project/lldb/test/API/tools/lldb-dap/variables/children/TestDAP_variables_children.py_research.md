# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/variables/children/TestDAP_variables_children.py

## Purpose
Tests variable child counts and returned child variables, including synthetic providers and return values with children.

## Important APIs/Data Structures
Classes: `TestDAP_variables_children` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_get_num_children, test_return_variable_with_children`.
Key harness calls: `build_and_launch`, `continue_to_breakpoints`, `get_local_variables`, `get_threads`, `request_evaluate`, `request_variables`, `set_function_breakpoints`, `set_source_breakpoints`.
Decorators/constraints: `@expectedFailureAll(archs=['arm$', 'arm64', 'aarch64'])`.

## Control Flow
Test methods `test_get_num_children, test_return_variable_with_children` drive setup/build, packet or DAP requests, and assertions. 

## Dependencies
- `lldbdap_testcase`
- `dap_server`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `os` filesystem/process helpers
- `re` regular expression matching

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Known platform failures indicate behavior is not uniform across targets. Line-number and breakpoint-comment assertions are brittle under fixture edits. Thread scheduling may affect event order or selected thread assertions.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
