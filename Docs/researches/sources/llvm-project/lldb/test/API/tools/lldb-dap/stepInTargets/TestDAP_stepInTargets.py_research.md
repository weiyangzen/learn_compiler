# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stepInTargets/TestDAP_stepInTargets.py

## Purpose
Exercises `stepInTargets` capability and target selection for a call expression with multiple candidate callees.

## Important APIs/Data Structures
Classes: `TestDAP_stepInTargets` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_basic, test_supported_capability_x86_arch, test_supported_capability_other_archs`.
Key harness calls: `build_and_launch`, `continue_to_breakpoints`, `continue_to_exit`, `get_capability`, `get_stackFrame`, `get_threads`, `request_stepInTargets`, `set_source_breakpoints`.
Decorators/constraints: `@expectedFailureAll(oslist=['windows'])`, `@skipIf(archs=['x86', 'x86_64'])`, `@skipIf(archs=no_match(['x86', 'x86_64']))`, `@skipIf(archs=no_match(['x86_64']))`.

## Control Flow
Test methods `test_basic, test_supported_capability_x86_arch, test_supported_capability_other_archs` drive setup/build, packet or DAP requests, and assertions. 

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
Known platform failures indicate behavior is not uniform across targets. Line-number and breakpoint-comment assertions are brittle under fixture edits. Thread scheduling may affect event order or selected thread assertions.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
