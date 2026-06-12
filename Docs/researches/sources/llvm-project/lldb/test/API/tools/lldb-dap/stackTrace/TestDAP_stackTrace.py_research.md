# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stackTrace/TestDAP_stackTrace.py

## Purpose
Covers DAP `stackTrace` pagination, frame formatting, source/line attribution, function-name-with-args formatting, custom StackFrameFormat settings, and module id reporting.

## Important APIs/Data Structures
Classes: `TestDAP_stackTrace` extends `lldbdap_testcase.DAPTestCaseBase` with methods `verify_stackFrames, verify_stackFrame, test_stackTrace, test_functionNameWithArgs, test_StackFrameFormat, test_stack_frame_module_id`.
Key harness calls: `build_and_launch`, `continue_to_breakpoints`, `continue_to_next_stop`, `get_dict_value`, `get_modules`, `get_stackFrames`, `get_stackFrames_and_totalFramesCount`, `set_source_breakpoints`.
Decorators/constraints: `@skipIfWindows`.

## Control Flow
The recursive fixture stops at depth 40; helper methods validate expected names, paths, and lines across full and paged stackTrace requests. Additional tests relaunch with custom frame formats and compare returned module ids with the modules response.

## Dependencies
- `lldbdap_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `os` filesystem/process helpers
- `re` regular expression matching

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Recursion depth, optimized tail calls, and platform unwinder differences can perturb frame count or names; custom format checks are string-sensitive.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
