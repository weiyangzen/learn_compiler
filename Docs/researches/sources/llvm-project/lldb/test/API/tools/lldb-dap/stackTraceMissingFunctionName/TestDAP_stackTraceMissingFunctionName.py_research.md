# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stackTraceMissingFunctionName/TestDAP_stackTraceMissingFunctionName.py

## Purpose
Checks that a crash at address zero still yields a stack frame name based on the program counter when no function name is available.

## Important APIs/Data Structures
Classes: `TestDAP_stackTraceMissingFunctionName` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_missingFunctionName`.
Key harness calls: `build_and_launch`, `continue_to_next_stop`, `get_stackFrames`.
Decorators/constraints: `@skipIfWindows`.

## Control Flow
Test methods `test_missingFunctionName` drive setup/build, packet or DAP requests, and assertions. 

## Dependencies
- `lldbdap_testcase`
- `lldbsuite.test.decorators`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-dap` through `DAPTestCaseBase`, which launches the adapter, sends DAP requests, receives events, and maps local build artifacts/source paths into protocol assertions.

## Risks
Platform-specific behavior is explicitly skipped or constrained, especially on Windows.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
