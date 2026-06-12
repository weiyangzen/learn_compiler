# Research: sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_hit_count/TestBreakpointHitCount.py

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/breakpoint/breakpoint_hit_count/TestBreakpointHitCount.py` is a Python LLDB API test/support file for LLDB breakpoint behavior. It defines 2 discovered test method(s) in BreakpointHitCountTestCase and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/data structures
- Test classes: BreakpointHitCountTestCase (TestBase).
- Functions/methods: test_breakpoint_location_hit_count, test_breakpoint_one_shot, setUp, do_test_breakpoint_location_hit_count.
- Test entry points: test_breakpoint_location_hit_count, test_breakpoint_one_shot.
- Embedded LLDB/driver command strings include: tb a.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Command-oriented checks execute LLDB commands and match expected output/state transitions after launch, continue, stop, or query operations.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: lldb, lldbsuite.test.decorators:*, lldbsuite.test.lldbtest:*, lldbsuite.test.lldbutil:get_stopped_thread, lldbsuite.test:lldbutil.
- Decorators/platform gates: add_test_categories(['pyapi']).

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.

## Risks
- Behavior is platform/toolchain-sensitive, as shown by decorators and expected-failure or skip annotations.
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.

## test/build signals
- Discovered test methods: test_breakpoint_location_hit_count, test_breakpoint_one_shot.
- Skip/xfail decorators are part of the expected buildbot signal.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
