# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/coreFile/TestDAP_coreFile.py

## Purpose
This Python source is a lldb-dap API test focused on core-file attachment and inspection through lldb-dap. It drives the debug adapter from the test harness and validates protocol-visible behavior for the fixture in the same test area.

## Important APIs/data structures
- Python declarations: classes `TestDAP_coreFile`; notable functions or methods `TestDAP_coreFile.test_core_file`, `TestDAP_coreFile.test_wrong_core_file`, `TestDAP_coreFile.test_core_file_stopped_reason`, `TestDAP_coreFile.test_core_file_source_mapping_array`, `TestDAP_coreFile.test_core_file_source_mapping_object`.
- Harness/API usage includes `self.dap_server.request_configurationDone`, `self.dap_server.request_continue`, `self.dap_server.request_next`, `self.dap_server.wait_for_stopped`, `request_configurationDone`, `request_continue`, `request_next`, `wait_for_stopped`, `thread_stop_reasons`.
- Assertions and expected values are encoded with 0 Python `assert` statements plus unittest-style checks; representative literals include `X86`, `Test that sourceMap property is correctly applied when loading a core`, `linux-x86_64.out`, `linux-x86_64.core`, `main.c`, `Expected failure in response {resp!r}`, `format`, `Failed to create the process`.
- Decorators/metadata include `skipIfLLVMTargetMissing('X86')`, `skipIfLLVMTargetMissing("X86")`, which can gate tests by platform, compiler, or feature availability.

## Control flow
- Test entry points are `TestDAP_coreFile.test_core_file`, `TestDAP_coreFile.test_wrong_core_file`, `TestDAP_coreFile.test_core_file_stopped_reason`, `TestDAP_coreFile.test_core_file_source_mapping_array`, `TestDAP_coreFile.test_core_file_source_mapping_object`; each method typically builds or selects a fixture, launches/attaches through lldb-dap, sends one or more DAP requests, then waits for stop/output/termination events before asserting the response body.
- Event ordering matters: the tests rely on request/response sequencing, stopped or output events, and teardown behavior being deterministic enough for the API test harness.

## Dependencies
- Imports/reference modules: `dap_server`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`, `lldbdap_testcase`, `os`. These are treated as external harness dependencies for this per-file report.
- The source path places the file under the `coreFile` lldb-dap test area, so it is coupled to the sibling fixture sources and Makefile conventions in that area when such files are present.

## Integration points
- Integrates with the LLDB API test runner through the Python test class naming and lldb-dap harness methods.
- Integrates with the Debug Adapter Protocol by issuing request helpers and checking response bodies/events rather than calling debugger internals directly.
- Integrates with compiled or scripted fixtures via source paths, line markers, environment values, launch arguments, and expected process IO named in the test body.

## Risks
- platform/compiler decorators show that behavior may be conditional and should not be generalized without checking the gate.
- line-sensitive assertions can break when fixture comments or source layout changes.

## Test/build signals
- Contains 5 test-style method(s) and 136 source line(s).
- Passing signal is a clean LLDB API test invocation for this file with expected DAP responses/events and no adapter crash or timeout.
- Build signal, when a compiled fixture is involved, comes from the sibling Makefile and the harness build step before launch or attach.
