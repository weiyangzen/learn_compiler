# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/watchpoint_size/TestWatchpointSizes.py

## Purpose
`sources/llvm-project/lldb/test/API/commands/watchpoints/watchpoint_size/TestWatchpointSizes.py` is a Python LLDB API test/support file for LLDB watchpoint command/API behavior. It defines 3 discovered test method(s) in WatchpointSizeTestCase and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/Data Structures
- Test classes: WatchpointSizeTestCase (TestBase).
- Functions/methods: setUp, test_byte_size_watchpoints_with_byte_selection, test_two_byte_watchpoints_with_word_selection, test_four_byte_watchpoints_with_dword_selection, run_watchpoint_size_test.
- Test entry points: test_byte_size_watchpoints_with_byte_selection, test_two_byte_watchpoints_with_word_selection, test_four_byte_watchpoints_with_dword_selection.
- Embedded LLDB/driver command strings include: run; thread list; watchpoint list -v; process continue; thread list; watchpoint list -v; process continue; thread list; watchpoint list -v; settings set auto-confirm true.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Command-oriented checks execute LLDB commands and match expected output/state transitions after launch, continue, stop, or query operations.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: lldb, lldbsuite.test.decorators:*, lldbsuite.test.lldbtest:*, lldbsuite.test:lldbutil.
- Decorators/platform gates: expectedFailureAll(archs=['s390x']).

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.

## Risks
- Behavior is platform/toolchain-sensitive, as shown by decorators and expected-failure or skip annotations.
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.

## Test and Build Signals
- Discovered test methods: test_byte_size_watchpoints_with_byte_selection, test_two_byte_watchpoints_with_word_selection, test_four_byte_watchpoints_with_dword_selection.
- Skip/xfail decorators are part of the expected buildbot signal.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
