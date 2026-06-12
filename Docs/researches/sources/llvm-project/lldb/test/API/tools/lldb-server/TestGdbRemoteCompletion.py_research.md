# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteCompletion.py

## Purpose
Tests lldb-server path autocomplete support through remote completion packets.

## Important APIs/Data Structures
Classes: `GdbRemoteCompletionTestCase` extends `gdbremote_testcase.GdbRemoteTestCaseBase` with methods `init_lldb_server, generate_hex_path, test_autocomplete_path`.
Key harness calls: `add_log_lines`, `build`, `do_handshake`, `expect_gdbremote_sequence`, `get_lldb_server_exe`.
Decorators/constraints: `@add_test_categories(['llgs'])`, `@skipIfRemote`.

## Control Flow
Test methods `test_autocomplete_path` drive setup/build, packet or DAP requests, and assertions. Helpers `init_lldb_server, generate_hex_path` centralize repeated setup or validation.

## Dependencies
- `gdbremote_testcase`
- `lldbgdbserverutils`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `os` filesystem/process helpers
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Raw packet regexes are sensitive to protocol formatting and ordering changes.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
