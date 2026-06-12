# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stackTrace/subtleFrames/TestDAP_subtleFrames.py

## Purpose
Ensures DAP stack traces hide or handle subtle libc++/std::function implementation frames around a user callback.

## Important APIs/Data Structures
Classes: `TestDAP_subtleFrames` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_subtleFrames`.
Key harness calls: `build_and_launch`, `continue_to_next_stop`, `get_stackFrames`, `set_source_breakpoints`.
Decorators/constraints: `@add_test_categories(['libc++'])`.

## Control Flow
Test methods `test_subtleFrames` drive setup/build, packet or DAP requests, and assertions. 

## Dependencies
- `lldbdap_testcase`
- `dap_server`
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
- Decorators encode platform/category expectations for the test runner.
