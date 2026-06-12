# Research: sources/llvm-project/lldb/test/API/debuginfod/SplitDWARF/TestDebuginfodDWP.py

## Purpose
`sources/llvm-project/lldb/test/API/debuginfod/SplitDWARF/TestDebuginfodDWP.py` is a Python LLDB API test/support file for LLDB debuginfod symbol and executable lookup. It defines 6 discovered test method(s) in DebugInfodDWPTests and encodes expected debugger behavior through harness commands, API calls, and assertions.

## Important APIs/Data Structures
- Test classes: DebugInfodDWPTests (TestBase).
- Functions/methods: test_normal_stripped, test_normal_stripped_split_with_dwp, test_normal_stripped_only_dwp, test_debuginfod_dwp_from_service, test_debuginfod_both_symfiles_from_service, test_debuginfod_both_okd_symfiles_from_service, try_breakpoint, config_test, getUUID.
- Test entry points: test_normal_stripped, test_normal_stripped_split_with_dwp, test_normal_stripped_only_dwp, test_debuginfod_dwp_from_service, test_debuginfod_both_symfiles_from_service, test_debuginfod_both_okd_symfiles_from_service.
- Embedded LLDB/driver command strings include: settings clear plugin.symbol-locator.debuginfod.server-urls.

## Control Flow
- The test runner discovers the `test*` methods, applies decorators, then each method builds or locates its fixture and drives LLDB commands/API calls.
- Command-oriented checks execute LLDB commands and match expected output/state transitions after launch, continue, stop, or query operations.
- Assertions and `expect` calls encode the observable pass/fail signals.

## Dependencies
- Imports: lldb, lldbsuite.test.decorators:*, lldbsuite.test.lldbtest:*, lldbsuite.test.lldbutil, os, shutil, tempfile.
- Decorators/platform gates: skipIfCurlSupportMissing; skipUnlessPlatform(['linux_freebsd_but_old_dwp_tools_on_build_bots_are_broken']).

## Integration Points
- Integrates with the LLDB API test harness through lldbsuite TestBase utilities, decorators, and command expectation helpers.
- Touches host resources such as files, subprocesses, sockets, or temporary directories as part of the test setup.

## Risks
- Behavior is platform/toolchain-sensitive, as shown by decorators and expected-failure or skip annotations.
- The test can be sensitive to debug info quality, stop reasons, thread scheduling, and exact LLDB command output.
- Depends on local symbol-server layout, build IDs, and curl/plugin availability.

## Test and Build Signals
- Discovered test methods: test_normal_stripped, test_normal_stripped_split_with_dwp, test_normal_stripped_only_dwp, test_debuginfod_dwp_from_service, test_debuginfod_both_symfiles_from_service, test_debuginfod_both_okd_symfiles_from_service.
- Skip/xfail decorators are part of the expected buildbot signal.
- A useful validation is running this file through `dotest.py` for its containing API-test directory after fixture build.
