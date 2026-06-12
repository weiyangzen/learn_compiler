# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/evaluate/TestDAP_evaluate.py

## Purpose
This Python source is a lldb-dap API test focused on DAP evaluate request behavior across scopes, expressions, variables, and pretty printing. It drives the debug adapter from the test harness and validates protocol-visible behavior for the fixture in the same test area.

## Important APIs/data structures
- Python declarations: classes `EvaluateResponseBody`, `TestDAP_evaluate`; notable functions or methods `TestDAP_evaluate.assertEvaluate`, `TestDAP_evaluate.assertEvaluateFailure`, `TestDAP_evaluate.isResultExpandedDescription`, `TestDAP_evaluate.isResultShortDescription`, `TestDAP_evaluate.isExpressionParsedExpected`, `TestDAP_evaluate.run_test_evaluate_expressions`, `TestDAP_evaluate.test_generic_evaluate_expressions`, `TestDAP_evaluate.test_repl_evaluate_expressions`, `TestDAP_evaluate.test_watch_evaluate_expressions`, `TestDAP_evaluate.test_hover_evaluate_expressions`, `TestDAP_evaluate.test_variable_evaluate_expressions`, `TestDAP_evaluate.test_clipboard_evaluate_expressions`.
- Harness/API usage includes `self.dap_server.request_evaluate`, `request_evaluate`, `self.set_source_breakpoints`, `self.continue_to_breakpoint`, `self.continue_to_exit`, `set_source_breakpoints`, `continue_to_breakpoint`, `continue_to_exit`.
- Assertions and expected values are encoded with 0 Python `assert` statements plus unittest-style checks; representative literals include `main.cpp`, `body`, `result`, `repl`, `clipboard`, `hover`, `a.out`, `Did not resolve all the breakpoints.`.
- Decorators/metadata include `skipIfWindows`, which can gate tests by platform, compiler, or feature availability.

## Control flow
- Test entry points are `TestDAP_evaluate.test_generic_evaluate_expressions`, `TestDAP_evaluate.test_repl_evaluate_expressions`, `TestDAP_evaluate.test_watch_evaluate_expressions`, `TestDAP_evaluate.test_hover_evaluate_expressions`, `TestDAP_evaluate.test_variable_evaluate_expressions`, `TestDAP_evaluate.test_clipboard_evaluate_expressions`; each method typically builds or selects a fixture, launches/attaches through lldb-dap, sends one or more DAP requests, then waits for stop/output/termination events before asserting the response body.
- Event ordering matters: the tests rely on request/response sequencing, stopped or output events, and teardown behavior being deterministic enough for the API test harness.

## Dependencies
- Imports/reference modules: `re`, `lldbdap_testcase`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `typing`. These are treated as external harness dependencies for this per-file report.
- The source path places the file under the `evaluate` lldb-dap test area, so it is coupled to the sibling fixture sources and Makefile conventions in that area when such files are present.

## Integration points
- Integrates with the LLDB API test runner through the Python test class naming and lldb-dap harness methods.
- Integrates with the Debug Adapter Protocol by issuing request helpers and checking response bodies/events rather than calling debugger internals directly.
- Integrates with compiled or scripted fixtures via source paths, line markers, environment values, launch arguments, and expected process IO named in the test body.

## Risks
- platform/compiler decorators show that behavior may be conditional and should not be generalized without checking the gate.
- line-sensitive assertions can break when fixture comments or source layout changes.

## Test/build signals
- Contains 6 test-style method(s) and 501 source line(s).
- Passing signal is a clean LLDB API test invocation for this file with expected DAP responses/events and no adapter crash or timeout.
- Build signal, when a compiled fixture is involved, comes from the sibling Makefile and the harness build step before launch or attach.
