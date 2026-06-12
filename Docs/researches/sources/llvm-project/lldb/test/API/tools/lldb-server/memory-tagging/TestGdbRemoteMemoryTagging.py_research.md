# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/memory-tagging/TestGdbRemoteMemoryTagging.py

## Purpose
- Exercises LLDB gdb-remote/lldb-server behavior through the LLDB test harness and explicit packet expectations.
- Test entry points include test_tag_read_qMemTags_packets, test_tag_write_QMemTags_packets.

## Important APIs/Data Structures
- Classes: TestGdbRemoteMemoryTagging(GdbRemoteTestCaseBase).
- Functions/methods: check_memtags_response, check_tag_read, prep_memtags_test, test_tag_read_qMemTags_packets, check_tag_write, test_tag_write_QMemTags_packets.
- Key helper calls observed: add_log_lines, expect_gdbremote_sequence, format, check_memtags_response, build, set_inferior_startup_launch, prep_debug_monitor_and_inferior, assertIsNotNone, get, int, skipTest, maybe_strict_output_regex, chr, skipUnlessArch, and 4 more.

## Control Flow
- Build/setup methods prepare an inferior, packet log lines are appended to `test_sequence`, and `expect_gdbremote_sequence()` validates the remote-protocol dialogue.
- The test builds local fixtures through `self.build()` before launching, attaching, or loading the resulting binary.
- LLDB command execution flows through `runCmd`/`expect`, then assertions compare command output, process status, or captured values.

## Dependencies
- Imports: gdbremote_testcase, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test.
- Decorators/conditions: skipUnlessArch('aarch64'), skipUnlessPlatform(['linux']), skipUnlessAArch64MTELinuxCompiler.
- Depends on the LLDB test runner conventions for build directories, platform selection, and assertion reporting.

## Integration Points
- Integrates with `GdbRemoteTestCaseBase`, which supplies debug-monitor connection, packet sequencing, inferior setup, and response parsers.
- Uses `lldbutil` helpers for breakpoints, target working-directory paths, process synchronization, or LLDB utility assertions.

## Risks
- Platform and architecture decorators are part of the contract; changing them can expose unsupported or flaky configurations.
- Packet and command-output regexes must track exact protocol spelling while allowing legitimate target-specific variation.

## Test and Build Signals
- Discovered by the LLDB API suite as 2 test method(s).
- Successful `self.build()` and subsequent process launch/attach are required build signals.
- Assertions and `expect` calls provide pass/fail signals at runtime.
- The file can self-skip when target capabilities are missing.
