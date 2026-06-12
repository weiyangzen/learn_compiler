# Research: sources/llvm-project/lldb/test/API/functionalities/always-run-threads/TestAlwaysRunThreadNames.py

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/always-run-threads/TestAlwaysRunThreadNames.py` is a Python LLDB API test/support file for LLDB always-run thread scheduling behavior. It defines 2 discovered test method(s) in AlwaysRunThreadNamesTestCase and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/data structures
- Test classes: AlwaysRunThreadNamesTestCase (TestBase).
- Functions/methods: test_always_run_thread_resumes_during_step, test_without_setting_thread_is_suspended.
- Test entry points: test_always_run_thread_resumes_during_step, test_without_setting_thread_is_suspended.
- Embedded LLDB/driver command strings include: settings set target.process.always-run-thread-names always-run; expression g_sync_with_helper = true.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Command-oriented checks execute LLDB commands and match expected output/state transitions after launch, continue, stop, or query operations.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: lldb, lldbsuite.test.decorators:*, lldbsuite.test.lldbtest:*, lldbsuite.test:lldbutil.
- Decorators/platform gates: skipIfWindows.

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.

## Risks
- Behavior is platform/toolchain-sensitive, as shown by decorators and expected-failure or skip annotations.
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.

## test/build signals
- Discovered test methods: test_always_run_thread_resumes_during_step, test_without_setting_thread_is_suspended.
- Skip/xfail decorators are part of the expected buildbot signal.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
