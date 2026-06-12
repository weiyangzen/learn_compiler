# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/memory/TestDAP_memory.py

## Purpose
This Python source is a lldb-dap API test focused on memory read/write DAP request behavior. It drives the debug adapter from the test harness and validates protocol-visible behavior for the fixture in the same test area.

## Important APIs/data structures
- Python declarations: classes `TestDAP_memory`; notable functions or methods `TestDAP_memory.test_memory_refs_variables`, `TestDAP_memory.test_memory_refs_evaluate`, `TestDAP_memory.test_memory_refs_set_variable`, `TestDAP_memory.test_readMemory`, `TestDAP_memory.test_writeMemory`.
- Harness/API usage includes `self.dap_server.request_readMemory`, `self.dap_server.request_evaluate('rawptr')['body'].keys`, `self.dap_server.request_evaluate`, `self.dap_server.get_local_variables`, `get_local_variables`, `request_evaluate`, `request_readMemory`, `self.set_source_breakpoints`, `self.continue_to_next_stop`, `self.continue_to_exit`, `self.set_local('rawptr', ptr_value + 2)['body'].keys`, `self.set_local`.
- Assertions and expected values are encoded with 0 Python `assert` statements plus unittest-style checks; representative literals include `main.cpp`, `a.out`, `memoryReference`, `rawptr`, `body`, `data`, `0x0`, `expect fail on reading memory.`.
- Decorators/metadata include `skipIfWindows`, `skipIf(oslist=['linux'], archs=['arm$'])`, `skipIf(oslist=["linux"], archs=["arm$"])`, which can gate tests by platform, compiler, or feature availability.

## Control flow
- Test entry points are `TestDAP_memory.test_memory_refs_variables`, `TestDAP_memory.test_memory_refs_evaluate`, `TestDAP_memory.test_memory_refs_set_variable`, `TestDAP_memory.test_readMemory`, `TestDAP_memory.test_writeMemory`; each method typically builds or selects a fixture, launches/attaches through lldb-dap, sends one or more DAP requests, then waits for stop/output/termination events before asserting the response body.
- Event ordering matters: the tests rely on request/response sequencing, stopped or output events, and teardown behavior being deterministic enough for the API test harness.

## Dependencies
- Imports/reference modules: `base64`, `dap_server`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`, `lldbdap_testcase`, `os`. These are treated as external harness dependencies for this per-file report.
- The source path places the file under the `memory` lldb-dap test area, so it is coupled to the sibling fixture sources and Makefile conventions in that area when such files are present.

## Integration points
- Integrates with the LLDB API test runner through the Python test class naming and lldb-dap harness methods.
- Integrates with the Debug Adapter Protocol by issuing request helpers and checking response bodies/events rather than calling debugger internals directly.
- Integrates with compiled or scripted fixtures via source paths, line markers, environment values, launch arguments, and expected process IO named in the test body.

## Risks
- platform/compiler decorators show that behavior may be conditional and should not be generalized without checking the gate.
- line-sensitive assertions can break when fixture comments or source layout changes.
- environment, working-directory, and console routing assumptions may vary across hosts.

## Test/build signals
- Contains 5 test-style method(s) and 209 source line(s).
- Passing signal is a clean LLDB API test invocation for this file with expected DAP responses/events and no adapter crash or timeout.
- Build signal, when a compiled fixture is involved, comes from the sibling Makefile and the harness build step before launch or attach.
