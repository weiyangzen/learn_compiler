# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/variables/TestDAP_variables.py

## Purpose
Broad DAP variables/scopes/evaluate/setVariable regression suite covering locals, globals, nested children, indexed variables, registers, value formats, return variables, DWARF error reporting, and variable id uniqueness.

## Important APIs/Data Structures
Classes: `TestDAP_variables` extends `lldbdap_testcase.DAPTestCaseBase` with methods `verify_values, verify_variables, darwin_dwarf_missing_obj, do_test_scopes_variables_setVariable_evaluate, test_scopes_variables_setVariable_evaluate, test_scopes_variables_setVariable_evaluate_with_descriptive_summaries, do_test_scopes_and_evaluate_expansion, test_scopes_and_evaluate_expansion, test_scopes_and_evaluate_expansion_with_descriptive_summaries, do_test_indexedVariables, test_return_variables, test_indexedVariables, test_indexedVariables_with_raw_child_for_synthetics, test_registers, test_darwin_dwarf_missing_obj, test_darwin_dwarf_missing_obj_with_symbol_ondemand_enabled, test_value_format, test_variable_id_uniqueness_simple`.
Module helpers: `make_buffer_verify_dict`.
Key harness calls: `build`, `build_and_launch`, `continue_to_breakpoint`, `continue_to_breakpoints`, `continue_to_next_stop`, `create_debug_adapter`, `get_global_variables`, `get_local_as_int`, `get_local_variable_child`, `get_local_variables`, `get_registers`, `get_stackFrame`, `get_stackFrames`, `get_threads`, `launch`, `request_evaluate`, `request_scopes`, `request_variables`.
Decorators/constraints: `@no_debug_info_test`, `@skipIfAsan`, `@skipIfWindows`, `@skipUnlessDarwin`.

## Control Flow
Helper dictionaries describe expected variable fields; tests launch `main.cpp`, stop at labeled breakpoints, query scopes/variables/evaluate/registers, mutate variables, page children with `start`/`count`, and verify adapter responses under normal and descriptive-summary modes.

## Dependencies
- `lldbdap_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `os` filesystem/process helpers
- `re` regular expression matching
- `json` response parsing/comparison

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Highly sensitive to compiler debug-info shape, STL/vector formatting, platform symbol qualification, Unicode/malformed string rendering, register availability, and Darwin dSYM/debug-map behavior.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
