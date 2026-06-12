# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteLaunch.py

## Purpose
Covers launch via `A` and `vRun` packets plus environment-setting packets.

## Important APIs/Data Structures
Classes: `GdbRemoteLaunchTestCase` extends `gdbremote_testcase.GdbRemoteTestCaseBase` with methods `test_launch_via_A, test_launch_via_vRun, test_launch_via_vRun_no_args, test_launch_failure_via_vRun, test_QEnvironment, test_QEnvironmentHexEncoded`.
Key harness calls: `add_log_lines`, `build`, `connect_to_debug_monitor`, `do_handshake`, `expect_gdbremote_sequence`.
Decorators/constraints: `@add_test_categories(['llgs'])`, `@skipIfRemote`, `@skipIfWindows`.

## Control Flow
Test methods `test_launch_via_A, test_launch_via_vRun, test_launch_via_vRun_no_args, test_launch_failure_via_vRun, test_QEnvironment, test_QEnvironmentHexEncoded` drive setup/build, packet or DAP requests, and assertions. 

## Dependencies
- `gdbremote_testcase`
- `lldbgdbserverutils`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Platform-specific behavior is explicitly skipped or constrained, especially on Windows. Raw packet regexes are sensitive to protocol formatting and ordering changes.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
