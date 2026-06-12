# Research: sources/llvm-project/lldb/test/API/tools/lldb-dap/instruction-breakpoint/TestDAP_instruction_breakpoint.py

## Purpose
This Python source is a lldb-dap API test focused on instruction breakpoint resolution and execution. It drives the debug adapter from the test harness and validates protocol-visible behavior for the fixture in the same test area.

## Important APIs/data structures
- Python declarations: classes `TestDAP_InstructionBreakpointTestCase`; notable functions or methods `TestDAP_InstructionBreakpointTestCase.setUp`, `TestDAP_InstructionBreakpointTestCase.test_instruction_breakpoint`, `TestDAP_InstructionBreakpointTestCase.instruction_breakpoint_test`.
- Harness/API usage includes `self.dap_server.request_setBreakpoints`, `self.dap_server.request_continue`, `self.dap_server.request_stackTrace`, `self.dap_server.request_setInstructionBreakpoints`, `request_setBreakpoints`, `request_continue`, `request_stackTrace`, `request_setInstructionBreakpoints`.
- Assertions and expected values are encoded with 0 Python `assert` statements plus unittest-style checks; representative literals include `main-copy.cpp`, `Sample test to ensure SBFrame::Disassemble produces SOME output`, `main.cpp`, `breakpoint 1`, `a.out`, `breakpoints`, `incorrect breakpoint source line`, `breakpoint is not verified`.
- Decorators/metadata include `skipIfWindows`, which can gate tests by platform, compiler, or feature availability.

## Control flow
- Test entry points are `TestDAP_InstructionBreakpointTestCase.test_instruction_breakpoint`; each method typically builds or selects a fixture, launches/attaches through lldb-dap, sends one or more DAP requests, then waits for stop/output/termination events before asserting the response body.
- Event ordering matters: the tests rely on request/response sequencing, stopped or output events, and teardown behavior being deterministic enough for the API test harness.

## Dependencies
- Imports/reference modules: `dap_server`, `shutil`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`, `lldbdap_testcase`, `os`, `lldb`. These are treated as external harness dependencies for this per-file report.
- The source path places the file under the `instruction-breakpoint` lldb-dap test area, so it is coupled to the sibling fixture sources and Makefile conventions in that area when such files are present.

## Integration points
- Integrates with the LLDB API test runner through the Python test class naming and lldb-dap harness methods.
- Integrates with the Debug Adapter Protocol by issuing request helpers and checking response bodies/events rather than calling debugger internals directly.
- Integrates with compiled or scripted fixtures via source paths, line markers, environment values, launch arguments, and expected process IO named in the test body.

## Risks
- platform/compiler decorators show that behavior may be conditional and should not be generalized without checking the gate.
- line-sensitive assertions can break when fixture comments or source layout changes.

## Test/build signals
- Contains 1 test-style method(s) and 99 source line(s).
- Passing signal is a clean LLDB API test invocation for this file with expected DAP responses/events and no adapter crash or timeout.
- Build signal, when a compiled fixture is involved, comes from the sibling Makefile and the harness build step before launch or attach.
