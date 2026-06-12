# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestLldbGdbServer.py

## Purpose
- Exercises LLDB gdb-remote/lldb-server behavior through the LLDB test harness and explicit packet expectations.
- Test entry points include test_thread_suffix_supported, test_list_threads_in_stop_reply_supported, test_c_packet_works, test_inferior_print_exit, test_first_launch_stop_reply_thread_matches_first_qC, test_attach_commandline_continue_app_exits.

## Important APIs/Data Structures
- Classes: LldbGdbServerTestCase(GdbRemoteTestCaseBase, DwarfOpcodeParser).
- Functions/methods: test_thread_suffix_supported, test_list_threads_in_stop_reply_supported, test_c_packet_works, test_inferior_print_exit, test_first_launch_stop_reply_thread_matches_first_qC, test_attach_commandline_continue_app_exits, qThreadInfo_contains_thread, test_qThreadInfo_contains_thread_launch, test_qThreadInfo_contains_thread_attach, qThreadInfo_matches_qC, test_qThreadInfo_matches_qC_launch, test_qThreadInfo_matches_qC_attach, test_p_returns_correct_data_size_for_each_qRegisterInfo_launch, Hg_switches_to_3_threads, and 15 more.
- Key helper calls observed: connect_to_debug_monitor, assertIsNotNone, do_handshake, add_log_lines, expect_gdbremote_sequence, build, prep_debug_monitor_and_inferior, maybe_strict_output_regex, assertEqual, get, skipIf, set_inferior_startup_attach, sleep, assertFalse, and 42 more.

## Control Flow
- Build/setup methods prepare an inferior, packet log lines are appended to `test_sequence`, and `expect_gdbremote_sequence()` validates the remote-protocol dialogue.
- The test builds local fixtures through `self.build()` before launching, attaching, or loading the resulting binary.

## Dependencies
- Imports: binascii, itertools, struct, gdbremote_testcase, lldbgdbserverutils, lldbsuite.support, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test.lldbdwarf, lldbsuite.test.
- Decorators/conditions: skipIfLinux, skipIfMTE, skipIfWindows, skipIf(oslist=['windows'], bugnumber='github.com/llvm/llvm-project/issues/138085'), expectedFailureAll(oslist=['windows']), skipIf(oslist=['linux'], archs=['aarch64'], bugnumber='github.com/llvm/llvm-project/issues/138085'), skipIf(compiler='clang', compiler_version=['<', '11.0']), add_test_categories(['llgs']), expectedFailureDarwin, expectedFailureNetBSD, and 3 more.
- Depends on the LLDB test runner conventions for build directories, platform selection, and assertion reporting.

## Integration Points
- Integrates with `GdbRemoteTestCaseBase`, which supplies debug-monitor connection, packet sequencing, inferior setup, and response parsers.
- Uses `lldbutil` helpers for breakpoints, target working-directory paths, process synchronization, or LLDB utility assertions.
- Uses `lldbgdbserverutils` for process probing and gdb-remote encoding utilities.

## Risks
- Platform and architecture decorators are part of the contract; changing them can expose unsupported or flaky configurations.
- Explicit sleeps make timing and attach sequencing sensitive to slow hosts or remote platforms.
- Packet and command-output regexes must track exact protocol spelling while allowing legitimate target-specific variation.
- Process-liveness checks can race with inferior exit or remote platform cleanup.

## Test and Build Signals
- Discovered by the LLDB API suite as 14 test method(s).
- Successful `self.build()` and subsequent process launch/attach are required build signals.
- Assertions and `expect` calls provide pass/fail signals at runtime.
