# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/vCont-threads/TestSignal.py

## Purpose
- Exercises LLDB gdb-remote/lldb-server behavior through the LLDB test harness and explicit packet expectations.
- Test entry points include test_signal_process_without_tid, test_signal_one_thread, test_signal_all_threads, test_signal_process_by_pid, test_signal_process_minus_one, test_signal_minus_one.

## Important APIs/Data Structures
- Classes: TestSignal(GdbRemoteTestCaseBase).
- Functions/methods: start_threads, send_and_check_signal, get_pid, test_signal_process_without_tid, test_signal_one_thread, test_signal_all_threads, test_signal_process_by_pid, test_signal_process_minus_one, test_signal_minus_one, test_signal_all_threads_by_pid, test_signal_minus_one_by_pid, test_signal_minus_one_by_minus_one, test_signal_two_of_three_threads, test_signal_two_signals.
- Key helper calls observed: prep_debug_monitor_and_inferior, add_log_lines, add_threadinfo_collection_packets, expect_gdbremote_sequence, assertIsNotNone, parse_threadinfo_packets, assertEqual, reset_test_sequence, len, str, splitlines, match, sorted, format, and 16 more.

## Control Flow
- Build/setup methods prepare an inferior, packet log lines are appended to `test_sequence`, and `expect_gdbremote_sequence()` validates the remote-protocol dialogue.
- The test builds local fixtures through `self.build()` before launching, attaching, or loading the resulting binary.

## Dependencies
- Imports: re, gdbremote_testcase, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test.
- Decorators/conditions: skipIfTargetDoesNotSupportThreads(), skipIfWindows, skipIfDarwin, expectedFailureNetBSD, expectedFailureAll(oslist=['freebsd'], bugnumber='github.com/llvm/llvm-project/issues/56086'), skipIfAsan, skipIf(oslist=['linux'], archs=['arm$', 'aarch64']), skipUnlessPlatform(['netbsd']), add_test_categories(['llgs']).
- Depends on the LLDB test runner conventions for build directories, platform selection, and assertion reporting.

## Integration Points
- Integrates with `GdbRemoteTestCaseBase`, which supplies debug-monitor connection, packet sequencing, inferior setup, and response parsers.
- Uses `lldbutil` helpers for breakpoints, target working-directory paths, process synchronization, or LLDB utility assertions.

## Risks
- Platform and architecture decorators are part of the contract; changing them can expose unsupported or flaky configurations.
- Packet and command-output regexes must track exact protocol spelling while allowing legitimate target-specific variation.

## Test and Build Signals
- Discovered by the LLDB API suite as 11 test method(s).
- Successful `self.build()` and subsequent process launch/attach are required build signals.
- Assertions and `expect` calls provide pass/fail signals at runtime.
