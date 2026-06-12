# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteSaveCore.py

## Purpose
Tests remote core dump save packets on supported BSD platforms.

## Important APIs/Data Structures
Classes: `TestGdbSaveCore` extends `gdbremote_testcase.GdbRemoteTestCaseBase` with methods `coredump_test, test_netbsd_path, test_netbsd_no_path, test_netbsd_bad_path`.
Key harness calls: `add_log_lines`, `build`, `expect_gdbremote_sequence`, `prep_debug_monitor_and_inferior`, `set_inferior_startup_attach`.
Decorators/constraints: `@skipUnlessPlatform(oslist=['freebsd', 'netbsd'])`.

## Control Flow
Test methods `test_netbsd_path, test_netbsd_no_path, test_netbsd_bad_path` drive setup/build, packet or DAP requests, and assertions. Helpers `coredump_test` centralize repeated setup or validation.

## Dependencies
- `gdbremote_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `binascii` for hex packet/path encoding
- `os` filesystem/process helpers
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Raw packet regexes are sensitive to protocol formatting and ordering changes.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
