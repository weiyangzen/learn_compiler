# Research: sources/llvm-project/lldb/test/API/functionalities/asan/TestMemoryHistory.py

## Purpose
`sources/llvm-project/lldb/test/API/functionalities/asan/TestMemoryHistory.py` is a Python LLDB API test/support file for LLDB AddressSanitizer integration. It defines 3 discovered test method(s) in MemoryHistoryTestCase and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/data structures
- Test classes: MemoryHistoryTestCase (TestBase).
- Functions/methods: test_compiler_rt_asan, test_libsanitizers_asan, test_libsanitizers_traces, setUp, check_traces, set_breakpoint, run_to_breakpoint, libsanitizers_traces_tests, libsanitizers_asan_tests, compiler_rt_asan_tests.
- Test entry points: test_compiler_rt_asan, test_libsanitizers_asan, test_libsanitizers_traces.
- Embedded LLDB/driver command strings include: memory history 'pointer'; run; thread list; env SanitizersAllocationTraces=all; env SanitizersAddress=1 MallocSanitizerZone=1; continue; thread list; memory history 0; run; thread list.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Command-oriented checks execute LLDB commands and match expected output/state transitions after launch, continue, stop, or query operations.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: lldb, lldbsuite.test.decorators:*, lldbsuite.test.lldbtest:*, lldbsuite.test:lldbplatform, lldbsuite.test:lldbutil, lldbsuite.test_event.build_exception:BuildError.
- Decorators/platform gates: expectedFailureNetBSD; skipIf(bugnumber='rdar://109913184&143590169'); skipIf(macos_version=['<', '15.5']); skipIfFreeBSD; skipUnlessAddressSanitizer; skipUnlessDarwin.

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.

## Risks
- Behavior is platform/toolchain-sensitive, as shown by decorators and expected-failure or skip annotations.
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.

## test/build signals
- Discovered test methods: test_compiler_rt_asan, test_libsanitizers_asan, test_libsanitizers_traces.
- Skip/xfail decorators are part of the expected buildbot signal.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
