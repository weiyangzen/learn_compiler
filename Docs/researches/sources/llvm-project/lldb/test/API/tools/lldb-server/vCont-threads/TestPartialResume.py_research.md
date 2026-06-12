# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/vCont-threads/TestPartialResume.py

## Purpose
- Exercises LLDB gdb-remote/lldb-server behavior through the LLDB test harness and explicit packet expectations.
- Test entry points include test_vCont_cxcx, test_vCont_cxcxt.

## Important APIs/Data Structures
- Classes: TestPartialResume(GdbRemoteTestCaseBase).
- Functions/methods: start_vCont_run_subset_of_threads_test, continue_and_get_threads_running, test_vCont_cxcx, test_vCont_cxcxt.
- Key helper calls observed: build, set_inferior_startup_launch, prep_debug_monitor_and_inferior, add_threadinfo_collection_packets, parse_threadinfo_packets, assertEqual, reset_test_sequence, add_log_lines, assertIn, expect_gdbremote_sequence, len, set, and 1 more, splitlines, and 9 more.

## Control Flow
- Build/setup methods prepare an inferior, packet log lines are appended to `test_sequence`, and `expect_gdbremote_sequence()` validates the remote-protocol dialogue.
- The test builds local fixtures through `self.build()` before launching, attaching, or loading the resulting binary.

## Dependencies
- Imports: re, gdbremote_testcase, lldbsuite.test.decorators, lldbsuite.test.lldbtest.
- Decorators/conditions: skipIfTargetDoesNotSupportThreads(), skipIfWindows, add_test_categories(['llgs']).
- Depends on the LLDB test runner conventions for build directories, platform selection, and assertion reporting.

## Integration Points
- Integrates with `GdbRemoteTestCaseBase`, which supplies debug-monitor connection, packet sequencing, inferior setup, and response parsers.

## Risks
- Platform and architecture decorators are part of the contract; changing them can expose unsupported or flaky configurations.
- Packet and command-output regexes must track exact protocol spelling while allowing legitimate target-specific variation.

## Test and Build Signals
- Discovered by the LLDB API suite as 2 test method(s).
- Successful `self.build()` and subsequent process launch/attach are required build signals.
- Assertions and `expect` calls provide pass/fail signals at runtime.
