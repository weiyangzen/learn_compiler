# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_ids/TestBreakpointIDs.py

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_ids/TestBreakpointIDs.py` is a Python LLDB API test/support file for LLDB breakpoint behavior. It defines 1 discovered test method(s) in BreakpointIDTestCase and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/data structures
- Test classes: BreakpointIDTestCase (TestBase).
- Functions/methods: test.
- Test entry points: test.
- Embedded LLDB/driver command strings include: breakpoint disable 1.1 - 2.2; breakpoint disable 2 - 2.2; breakpoint disable 2.1 - 2; breakpoint disable 2.1 - 2.2; breakpoint enable 2.*.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Command-oriented checks execute LLDB commands and match expected output/state transitions after launch, continue, stop, or query operations.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: lldb, lldbsuite.test.lldbtest:*, lldbsuite.test.lldbutil.

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.

## Risks
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.

## test/build signals
- Discovered test methods: test.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
