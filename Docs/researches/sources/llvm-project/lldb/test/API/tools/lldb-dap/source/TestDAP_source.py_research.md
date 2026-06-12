# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/source/TestDAP_source.py

## Purpose
Validates DAP `source` responses for ordinary source frames and synthesized disassembly-backed source references.

## Important APIs/Data Structures
Classes: `TestDAP_source` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_source`.
Key harness calls: `build_and_launch`, `continue_to_breakpoints`, `get_dict_value`, `get_stackFrames_and_totalFramesCount`, `request_custom`, `request_source`, `set_source_breakpoints`.
Decorators/constraints: `@skipIfWindows`.

## Control Flow
The test launches the fixture, stops in `handler`, verifies invalid `sourceReference` errors, inspects the stack, and requests content for the nodebug `add` frame whose source is represented as disassembly.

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
Assertions depend on exact frame ordering, source paths, line numbers, and the adapter assigning disassembly references only to frames without source debug info.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
