# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/launch/TestDAP_launch_stopOnEntry.py

## Purpose
This Python source is a lldb-dap API test focused on program launch options, launch commands, environment, stdio, and termination behavior. It drives the debug adapter from the test harness and validates protocol-visible behavior for the fixture in the same test area.

## Important APIs/data structures
- Python declarations: classes `TestDAP_launch_stopOnEntry`; notable functions or methods `TestDAP_launch_stopOnEntry.test`.
- Harness/API usage includes `self.dap_server.request_configurationDone`, `self.dap_server.wait_for_stopped`, `self.dap_server.thread_stop_reasons.items`, `request_configurationDone`, `wait_for_stopped`, `thread_stop_reasons`.
- Assertions and expected values are encoded with 0 Python `assert` statements plus unittest-style checks; representative literals include `a.out`, `expected stopped event during launch`, `reason`, `breakpoint`, `verify stop isn't "main" breakpoint`.

## Control flow
- Test entry points are `TestDAP_launch_stopOnEntry.test`; each method typically builds or selects a fixture, launches/attaches through lldb-dap, sends one or more DAP requests, then waits for stop/output/termination events before asserting the response body.
- Event ordering matters: the tests rely on request/response sequencing, stopped or output events, and teardown behavior being deterministic enough for the API test harness.

## Dependencies
- Imports/reference modules: `lldbdap_testcase`. These are treated as external harness dependencies for this per-file report.
- The source path places the file under the `launch` lldb-dap test area, so it is coupled to the sibling fixture sources and Makefile conventions in that area when such files are present.

## Integration points
- Integrates with the LLDB API test runner through the Python test class naming and lldb-dap harness methods.
- Integrates with the Debug Adapter Protocol by issuing request helpers and checking response bodies/events rather than calling debugger internals directly.
- Integrates with compiled or scripted fixtures via source paths, line markers, environment values, launch arguments, and expected process IO named in the test body.

## Risks
- the main risk is drift between DAP response shape and the exact assertions encoded in this file.

## Test/build signals
- Contains 1 test-style method(s) and 28 source line(s).
- Passing signal is a clean LLDB API test invocation for this file with expected DAP responses/events and no adapter crash or timeout.
- Build signal, when a compiled fixture is involved, comes from the sibling Makefile and the harness build step before launch or attach.
