# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/auto_continue/TestBreakpointAutoContinue.py

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/breakpoint/auto_continue/TestBreakpointAutoContinue.py` is a Python LLDB API test/support file for LLDB breakpoint behavior. It defines 3 discovered test method(s) in BreakpointAutoContinue and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/data structures
- Test classes: BreakpointAutoContinue (TestBase).
- Functions/methods: test_breakpoint_auto_continue, test_auto_continue_with_command, test_auto_continue_on_location, make_target_and_bkpt, launch_it, simple_auto_continue, auto_continue_with_command, auto_continue_location.
- Test entry points: test_breakpoint_auto_continue, test_auto_continue_with_command, test_auto_continue_on_location.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: lldb, lldbsuite.test.lldbtest:*, lldbsuite.test.lldbutil.

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.

## Risks
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.

## test/build signals
- Discovered test methods: test_breakpoint_auto_continue, test_auto_continue_with_command, test_auto_continue_on_location.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
