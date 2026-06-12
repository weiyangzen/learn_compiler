# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_in_delayslot/TestAvoidBreakpointInDelaySlot.py

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_in_delayslot/TestAvoidBreakpointInDelaySlot.py` is a Python LLDB API test/support file for LLDB breakpoint behavior. It defines 1 discovered test method(s) in AvoidBreakpointInDelaySlotAPITestCase and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/data structures
- Test classes: AvoidBreakpointInDelaySlotAPITestCase (TestBase).
- Functions/methods: test, function.
- Test entry points: test.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: lldb, lldbsuite.test.decorators:*, lldbsuite.test.lldbtest:*, lldbsuite.test:lldbutil, re.
- Decorators/platform gates: skipIf(archs=no_match(re.compile('mips*'))).

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.

## Risks
- Behavior is platform/toolchain-sensitive, as shown by decorators and expected-failure or skip annotations.
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.

## test/build signals
- Discovered test methods: test.
- Skip/xfail decorators are part of the expected buildbot signal.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
