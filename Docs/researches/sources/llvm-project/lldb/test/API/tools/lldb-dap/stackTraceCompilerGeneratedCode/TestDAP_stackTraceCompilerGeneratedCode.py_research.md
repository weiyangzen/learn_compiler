# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/stackTraceCompilerGeneratedCode/TestDAP_stackTraceCompilerGeneratedCode.py

## Purpose
Checks stackTrace behavior when a non-leaf caller contains compiler-generated or line-zero code after the call site.

## Important APIs/Data Structures
Classes: `TestDAP_stackTraceCompilerGeneratedCode` extends `lldbdap_testcase.DAPTestCaseBase` with methods `test_non_leaf_frame_compiler_generate_code`.
Key harness calls: `build_and_launch`, `continue_to_breakpoints`, `continue_to_exit`, `get_stackFrames`, `set_source_breakpoints`.

## Control Flow
Test methods `test_non_leaf_frame_compiler_generate_code` drive setup/build, packet or DAP requests, and assertions. 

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
Line-number and breakpoint-comment assertions are brittle under fixture edits.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
