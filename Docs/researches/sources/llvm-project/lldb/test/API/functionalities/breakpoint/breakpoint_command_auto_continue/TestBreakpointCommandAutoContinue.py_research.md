# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_command_auto_continue/TestBreakpointCommandAutoContinue.py

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_command_auto_continue/TestBreakpointCommandAutoContinue.py` is a Python LLDB API test/support file for LLDB breakpoint behavior. It defines 1 discovered test method(s) in BreakpointCommandAutoContinueTestCase and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/data structures
- Test classes: BreakpointCommandAutoContinueTestCase (PExpectTest).
- Functions/methods: test_breakpoint_command_auto_continue.
- Test entry points: test_breakpoint_command_auto_continue.
- Embedded LLDB/driver command strings include: breakpoint set --name break_here; breakpoint command add --python-function bpcmd.write_ok 1; PASSED.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Command-oriented checks execute LLDB commands and match expected output/state transitions after launch, continue, stop, or query operations.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: lldbsuite.test.decorators:*, lldbsuite.test.lldbpexpect:PExpectTest, lldbsuite.test.lldbtest:*, os.

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.
- Uses pexpect-style driver interaction, so terminal prompts and process lifetime are part of the contract.
- Coordinates with adjacent Python callback modules in the same test directory for command callback behavior.
- Touches host resources such as files, subprocesses, sockets, or temporary directories as part of the test setup.

## Risks
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.
- Driver or subprocess timing can introduce flakes if prompts, EOF handling, or process cleanup changes.

## test/build signals
- Discovered test methods: test_breakpoint_command_auto_continue.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
