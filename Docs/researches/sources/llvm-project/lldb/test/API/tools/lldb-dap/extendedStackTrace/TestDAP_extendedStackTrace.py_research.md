# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/extendedStackTrace/TestDAP_extendedStackTrace.py

## Purpose
This Python source is a lldb-dap API test focused on extended stack trace presentation for stopped threads. It drives the debug adapter from the test harness and validates protocol-visible behavior for the fixture in the same test area.

## Important APIs/data structures
- Python declarations: classes `TestDAP_extendedStackTrace`; notable functions or methods `TestDAP_extendedStackTrace.build_and_run`, `TestDAP_extendedStackTrace.test_stackTrace`, `TestDAP_extendedStackTrace.test_stackTraceWithFormat`.
- Harness/API usage includes `self.set_source_breakpoints`, `self.continue_to_next_stop`, `set_source_breakpoints`, `continue_to_next_stop`.
- Assertions and expected values are encoded with 0 Python `assert` statements plus unittest-style checks; representative literals include `main.m`, `a.out`, `breakpoint 1`, `expect correct number of breakpoints`, `expect >= 3 frames`, `one`, `two`, `three`.
- Decorators/metadata include `skipUnlessDarwin`, which can gate tests by platform, compiler, or feature availability.

## Control flow
- Test entry points are `TestDAP_extendedStackTrace.test_stackTrace`, `TestDAP_extendedStackTrace.test_stackTraceWithFormat`; each method typically builds or selects a fixture, launches/attaches through lldb-dap, sends one or more DAP requests, then waits for stop/output/termination events before asserting the response body.
- Event ordering matters: the tests rely on request/response sequencing, stopped or output events, and teardown behavior being deterministic enough for the API test harness.

## Dependencies
- Imports/reference modules: `os`, `lldbdap_testcase`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test.lldbplatformutil`. These are treated as external harness dependencies for this per-file report.
- The source path places the file under the `extendedStackTrace` lldb-dap test area, so it is coupled to the sibling fixture sources and Makefile conventions in that area when such files are present.

## Integration points
- Integrates with the LLDB API test runner through the Python test class naming and lldb-dap harness methods.
- Integrates with the Debug Adapter Protocol by issuing request helpers and checking response bodies/events rather than calling debugger internals directly.
- Integrates with compiled or scripted fixtures via source paths, line markers, environment values, launch arguments, and expected process IO named in the test body.

## Risks
- platform/compiler decorators show that behavior may be conditional and should not be generalized without checking the gate.
- line-sensitive assertions can break when fixture comments or source layout changes.
- environment, working-directory, and console routing assumptions may vary across hosts.

## Test/build signals
- Contains 2 test-style method(s) and 125 source line(s).
- Passing signal is a clean LLDB API test invocation for this file with expected DAP responses/events and no adapter crash or timeout.
- Build signal, when a compiled fixture is involved, comes from the sibling Makefile and the harness build step before launch or attach.
