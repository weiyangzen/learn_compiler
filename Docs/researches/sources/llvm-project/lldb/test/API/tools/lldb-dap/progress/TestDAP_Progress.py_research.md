# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/progress/TestDAP_Progress.py

## Purpose
This Python source is a lldb-dap API test focused on progress event emission and cancellation-facing reporting. It drives the debug adapter from the test harness and validates protocol-visible behavior for the fixture in the same test area.

## Important APIs/data structures
- Python declarations: classes `TestDAP_progress`; notable functions or methods `TestDAP_progress.verify_progress_events`, `TestDAP_progress.test`.
- Harness/API usage includes `self.dap_server.wait_for_event`, `self.dap_server.progress_events.clear`, `self.dap_server.request_evaluate`, `wait_for_event`, `progress_events`, `request_evaluate`.
- Assertions and expected values are encoded with 0 Python `assert` statements plus unittest-style checks; representative literals include `a.out`, `Progress_emitter.py`, ``test-progress --total 3 --seconds 1`, ``test-progress --total 3 --seconds 1 --no-details`, ``test-progress --seconds 1`, ``test-progress --seconds 1 --no-details`, `progressEnd`, `event`.
- Decorators/metadata include `skipIfWindows`, which can gate tests by platform, compiler, or feature availability.

## Control flow
- Test entry points are `TestDAP_progress.test`; each method typically builds or selects a fixture, launches/attaches through lldb-dap, sends one or more DAP requests, then waits for stop/output/termination events before asserting the response body.
- Event ordering matters: the tests rely on request/response sequencing, stopped or output events, and teardown behavior being deterministic enough for the API test harness.

## Dependencies
- Imports/reference modules: `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `json`, `os`, `time`, `re`, `lldbdap_testcase`. These are treated as external harness dependencies for this per-file report.
- The source path places the file under the `progress` lldb-dap test area, so it is coupled to the sibling fixture sources and Makefile conventions in that area when such files are present.

## Integration points
- Integrates with the LLDB API test runner through the Python test class naming and lldb-dap harness methods.
- Integrates with the Debug Adapter Protocol by issuing request helpers and checking response bodies/events rather than calling debugger internals directly.
- Integrates with compiled or scripted fixtures via source paths, line markers, environment values, launch arguments, and expected process IO named in the test body.

## Risks
- platform/compiler decorators show that behavior may be conditional and should not be generalized without checking the gate.
- process lifetime and cancellation paths are sensitive to races between requests and events.
- environment, working-directory, and console routing assumptions may vary across hosts.

## Test/build signals
- Contains 1 test-style method(s) and 100 source line(s).
- Passing signal is a clean LLDB API test invocation for this file with expected DAP responses/events and no adapter crash or timeout.
- Build signal, when a compiled fixture is involved, comes from the sibling Makefile and the harness build step before launch or attach.
