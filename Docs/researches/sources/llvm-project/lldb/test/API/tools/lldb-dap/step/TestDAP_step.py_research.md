# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/step/TestDAP_step.py

## Purpose
Covers DAP stepping operations, source/line reporting, thread selection, and stepping over inline functions.

## Important APIs/Data Structures
Classes: `TestDAP_step` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_step, test_step_over_inlined_function`.
Key harness calls: `build_and_launch`, `continue_to_breakpoints`, `continue_to_exit`, `get_local_as_int`, `get_source_and_line`, `get_stackFrames`, `get_thread_id`, `get_threads`, `set_source_breakpoints`.
Decorators/constraints: `@skipIfWindows`.

## Control Flow
Test methods `test_step, test_step_over_inlined_function` drive setup/build, packet or DAP requests, and assertions. 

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
Platform-specific behavior is explicitly skipped or constrained, especially on Windows. Line-number and breakpoint-comment assertions are brittle under fixture edits. Thread scheduling may affect event order or selected thread assertions.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
