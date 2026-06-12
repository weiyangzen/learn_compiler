# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/breakpoint/TestDAP_setBreakpoints.py

## Purpose
This Python source is a lldb-dap API test focused on breakpoint placement, verification, logpoint, exception, and function-breakpoint behavior. It drives the debug adapter from the test harness and validates protocol-visible behavior for the fixture in the same test area.

## Important APIs/data structures
- Python declarations: classes `TestDAP_setBreakpoints`; notable functions or methods `TestDAP_setBreakpoints.setUp`, `TestDAP_setBreakpoints.test_source_map`, `TestDAP_setBreakpoints.test_set_and_clear`, `TestDAP_setBreakpoints.test_clear_breakpoints_unset_breakpoints`, `TestDAP_setBreakpoints.test_functionality`, `TestDAP_setBreakpoints.test_column_breakpoints`, `TestDAP_setBreakpoints.test_hit_multiple_breakpoints`.
- Harness/API usage includes `self.dap_server.request_setBreakpoints`, `self.dap_server.request_continue`, `self.dap_server.request_testGetTargetBreakpoints`, `self.dap_server.get_local_variable_value`, `self.dap_server.request_stackTrace`, `request_setBreakpoints`, `request_continue`, `request_stackTrace`, `request_testGetTargetBreakpoints`, `get_local_variable_value`, `self.set_source_breakpoints`, `self.continue_to_breakpoints`.
- Assertions and expected values are encoded with 0 Python `assert` statements plus unittest-style checks; representative literals include `main-copy.cpp`, `other-copy.c`, `Test setting multiple breakpoints in the same line at different columns.`, `moved_main`, `moved_other`, `main.cpp`, `break 12`, `other.c`.
- Decorators/metadata include `skipIfTargetDoesNotSupportSharedLibraries()`, `skipIfWindows`, which can gate tests by platform, compiler, or feature availability.

## Control flow
- Test entry points are `TestDAP_setBreakpoints.test_source_map`, `TestDAP_setBreakpoints.test_set_and_clear`, `TestDAP_setBreakpoints.test_clear_breakpoints_unset_breakpoints`, `TestDAP_setBreakpoints.test_functionality`, `TestDAP_setBreakpoints.test_column_breakpoints`, `TestDAP_setBreakpoints.test_hit_multiple_breakpoints`; each method typically builds or selects a fixture, launches/attaches through lldb-dap, sends one or more DAP requests, then waits for stop/output/termination events before asserting the response body.
- Event ordering matters: the tests rely on request/response sequencing, stopped or output events, and teardown behavior being deterministic enough for the API test harness.

## Dependencies
- Imports/reference modules: `dap_server`, `shutil`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`, `lldbdap_testcase`, `os`. These are treated as external harness dependencies for this per-file report.
- The source path places the file under the `breakpoint` lldb-dap test area, so it is coupled to the sibling fixture sources and Makefile conventions in that area when such files are present.

## Integration points
- Integrates with the LLDB API test runner through the Python test class naming and lldb-dap harness methods.
- Integrates with the Debug Adapter Protocol by issuing request helpers and checking response bodies/events rather than calling debugger internals directly.
- Integrates with compiled or scripted fixtures via source paths, line markers, environment values, launch arguments, and expected process IO named in the test body.

## Risks
- platform/compiler decorators show that behavior may be conditional and should not be generalized without checking the gate.
- line-sensitive assertions can break when fixture comments or source layout changes.

## Test/build signals
- Contains 6 test-style method(s) and 437 source line(s).
- Passing signal is a clean LLDB API test invocation for this file with expected DAP responses/events and no adapter crash or timeout.
- Build signal, when a compiled fixture is involved, comes from the sibling Makefile and the harness build step before launch or attach.
