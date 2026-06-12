# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestNonStop.py

## Purpose
- Exercises LLDB gdb-remote/lldb-server behavior through the LLDB test harness and explicit packet expectations.
- Test entry points include test_run, test_vCtrlC, test_exit, test_exit_query, test_multiple_C_continue_with_signal, test_multiple_c_continue_with_addr.

## Important APIs/Data Structures
- Classes: LldbGdbServerTestCase(GdbRemoteTestCaseBase).
- Functions/methods: test_run, test_vCtrlC, test_exit, test_exit_query, multiple_resume_test, test_multiple_C_continue_with_signal, test_multiple_c_continue_with_addr, test_multiple_s_single_step_with_addr, test_multiple_vCont, test_vCont_then_stop, vCont_then_partial_stop_test, test_vCont_then_partial_stop, test_vCont_then_partial_stop_run_both, test_stdio, and 2 more.
- Key helper calls observed: add_test_categories, build, set_inferior_startup_launch, prep_debug_monitor_and_inferior, add_log_lines, expect_gdbremote_sequence, get_signal_number, set, range, assertEqual, reset_test_sequence, assertNotIn, and 8 more, format, and 5 more.

## Control Flow
- Build/setup methods prepare an inferior, packet log lines are appended to `test_sequence`, and `expect_gdbremote_sequence()` validates the remote-protocol dialogue.
- The test builds local fixtures through `self.build()` before launching, attaching, or loading the resulting binary.

## Dependencies
- Imports: lldbsuite.test.decorators, lldbsuite.test.lldbtest, gdbremote_testcase.
- Decorators/conditions: skipIfWindows, add_test_categories(['llgs']).
- Depends on the LLDB test runner conventions for build directories, platform selection, and assertion reporting.

## Integration Points
- Integrates with `GdbRemoteTestCaseBase`, which supplies debug-monitor connection, packet sequencing, inferior setup, and response parsers.
- Uses `lldbutil` helpers for breakpoints, target working-directory paths, process synchronization, or LLDB utility assertions.

## Risks
- Platform and architecture decorators are part of the contract; changing them can expose unsupported or flaky configurations.
- Packet and command-output regexes must track exact protocol spelling while allowing legitimate target-specific variation.

## Test and Build Signals
- Discovered by the LLDB API suite as 14 test method(s).
- Successful `self.build()` and subsequent process launch/attach are required build signals.
- Assertions and `expect` calls provide pass/fail signals at runtime.
