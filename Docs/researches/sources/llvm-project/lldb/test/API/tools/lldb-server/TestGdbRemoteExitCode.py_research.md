# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteExitCode.py

## Purpose
Confirms remote process exit packets report expected exit statuses.

## Important APIs/Data Structures
Classes: `TestGdbRemoteExitCode` extends `GdbRemoteTestCaseBase` with methods `_test_inferior_exit, test_inferior_exit_0, test_inferior_exit_42`.
Key harness calls: `add_log_lines`, `build`, `expect_gdbremote_sequence`, `prep_debug_monitor_and_inferior`.

## Control Flow
Test methods `test_inferior_exit_0, test_inferior_exit_42` drive setup/build, packet or DAP requests, and assertions. Helpers `_test_inferior_exit` centralize repeated setup or validation.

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
Raw packet regexes are sensitive to protocol formatting and ordering changes.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
