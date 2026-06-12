# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/address_breakpoints/TestAddressBreakpoints.py

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/breakpoint/address_breakpoints/TestAddressBreakpoints.py` is a Python LLDB API test/support file for LLDB breakpoint behavior. It defines 1 discovered test method(s) in AddressBreakpointTestCase and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/data structures
- Test classes: AddressBreakpointTestCase (TestBase).
- Functions/methods: test_address_breakpoints, address_breakpoints.
- Test entry points: test_address_breakpoints.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: lldb, lldbsuite.test.lldbtest:*, lldbsuite.test.lldbutil, lldbsuite.test.lldbutil:get_threads_stopped_at_breakpoint.

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.

## Risks
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.

## test/build signals
- Discovered test methods: test_address_breakpoints.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
