# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/lldbutil.py

## Purpose

`lldbutil.py` is the LLDB Python test suite's shared utility module. It centralizes small filesystem helpers, LLDB enum formatting, breakpoint command wrappers, process/thread inspection helpers, stack/register formatting, remote-platform file operations, packet-log parsing, Apple simulator helpers, and gdb-remote packet helpers used by many tests.

## Important APIs and Data Structures

- Program and path helpers: `is_exe`, `which`, `mkdir_p`, `join_remote_paths`, and `append_to_process_working_directory`.
- Apple SDK/simulator helpers: `get_xcode_sdk`, `get_xcode_sdk_version`, `get_xcode_sdk_root`, `get_xcode_clang`, `get_latest_apple_simulator`, and `launch_exe_in_apple_simulator`.
- Breakpoint command helpers: `run_break_set_by_*`, `run_break_set_command`, `check_breakpoint_result`, and `check_breakpoint`.
- Runtime helpers: `run_to_name_breakpoint`, `run_to_source_breakpoint`, `run_to_line_breakpoint`, `continue_to_breakpoint`, `get_stopped_threads`, and crash-detection helpers.
- Presentation helpers: `state_type_to_str`, `stop_reason_to_str`, `symbol_type_to_str`, `value_type_to_str`, `print_stacktrace`, `BasicFormatter`, `ChildVisitingFormatter`, and `RecursiveDescentFormatter`.
- Remote and packet helpers: `install_to_target`, `read_file_on_target`, `wait_for_file_on_target`, `packetlog_get_process_info`, `packetlog_get_dylib_info`, `send_packet_get_reply`, and `get_qsupported_capabilities`.

## Control Flow

Most call sites enter through a high-level test helper, such as setting a breakpoint or running to a breakpoint. Breakpoint helpers build either the newer `breakpoint add` command or older `breakpoint set` command depending on global `g_use_break_add`, execute the command through the test object, parse expected output with regular expressions, and assert location metadata. Run-to-breakpoint helpers create an `SBTarget`, apply environment or shared-library registration, launch with `SBLaunchInfo`, retry known iOS simulator boot failures, and then validate that the stopped process has one or more threads at the expected breakpoint.

Thread, frame, and register helpers are mostly read-only traversals over LLDB SB API objects. Remote helpers branch on `lldb.remote_platform`; local paths are read directly, while remote paths go through `SBPlatform.Install` or `SBPlatform.Get`. Packet-log parsers scan log lines for specific gdb-remote packets and decode selected responses.

## Dependencies

The module depends heavily on the LLDB Python SB API, `lldbtest_config`, `configuration`, and `gdbclientutils.escape_binary`. It also uses standard modules including `os`, `subprocess`, `json`, `re`, `signal`, `time`, and `io`. Several helpers assume the test object provides LLDB test-suite methods such as `runCmd`, `expect`, `match`, `assertTrue`, `getBuildArtifact`, `get_process_working_directory`, and `run_platform_command`.

## Integration Points

This is a broad integration layer between individual LLDB tests and debugger/runtime services. It connects command-line LLDB output to assertions, wraps SB API launch and breakpoint behavior, normalizes platform-specific signal and crash behavior, copies files between host and remote targets, and exercises low-level gdb-remote packets. The global `configuration` and `lldb.remote_platform` values make it sensitive to the dotest environment.

## Risks

The breakpoint parser is coupled to exact command output formats, so CLI wording changes can break many tests. `int_to_bytearray` and `bytearray_to_int` contain duplicate `bytesize == 4` branches where the apparent 8-byte case is unreachable. Remote path joining is platform-name-sensitive and may not cover future remote Windows naming. Simulator selection compares runtime strings, which may not be a true semantic version ordering. Helpers that poll files or simulator stderr can hang or delay tests if expected output never arrives.

## Test/Build Signals

Signals are mostly test-suite behavioral: breakpoint helpers should return valid breakpoint IDs and assert expected locations; run-to-breakpoint helpers should leave `SBProcess` stopped at the intended breakpoint; packet helpers should parse expected gdb-remote responses. Build relevance is indirect: tests using this file must import `lldb` successfully and run under dotest with configured compiler, platform, and remote settings.
