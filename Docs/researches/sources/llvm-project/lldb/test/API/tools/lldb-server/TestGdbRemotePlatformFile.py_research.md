# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemotePlatformFile.py

## Purpose
Validates `vFile` platform file packets including open/read/write/close, append/truncate/create/exclusive modes, size, mode, exists, fstat, and error encodings.

## Important APIs/Data Structures
Classes: `GDBStat` extends `typing.NamedTuple`; `TestGdbRemotePlatformFile` extends `GdbRemoteTestCaseBase` with methods `test_platform_file_rdonly, test_platform_file_wronly, test_platform_file_rdwr, test_platform_file_wronly_append, test_platform_file_rdwr_append, test_platform_file_wronly_trunc, test_platform_file_rdwr_trunc, test_platform_file_wronly_creat, test_platform_file_wronly_creat_excl, test_platform_file_wronly_fail, test_platform_file_wronly_creat_excl_fail, test_platform_file_size, test_platform_file_mode, test_platform_file_mode_fail, test_platform_file_exists, test_platform_file_exists_not, test_platform_file_fstat, expect_error, vFile_test`.
Module helpers: `uint32_or_zero`, `uint32_or_max`, `uint32_trunc`.
Key harness calls: `add_log_lines`, `connect_to_debug_monitor`, `do_handshake`, `expect_gdbremote_sequence`.
Decorators/constraints: `@add_test_categories(['llgs'])`, `@skipIf(hostoslist=['windows'])`, `@skipIfWindows`.

## Control Flow
Tests connect to the debug monitor, handshake, create or install target-side temp files, send hex-encoded `vFile:*` packets, parse `$F...` replies, and compare file contents/stat fields with expected host-side values.

## Dependencies
- `gdbremote_testcase`
- `lldbgdbserverutils`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `binascii` for hex packet/path encoding
- `os` filesystem/process helpers
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
File-mode bits, stat layout, errno values, path installation, endianness, and host/target filesystem differences can cause failures; Windows is mostly skipped.

## Test and Build Signals
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
