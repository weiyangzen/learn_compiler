# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/qSupported/TestGdbRemote_qSupported.py

## Purpose
- Exercises LLDB gdb-remote/lldb-server behavior through the LLDB test harness and explicit packet expectations.
- Test entry points include test_qSupported_returns_known_stub_features, test_qSupported_auvx, test_qSupported_libraries_svr4, test_qSupported_siginfo_read, test_qSupported_QPassSignals, test_qSupported_fork_events.

## Important APIs/Data Structures
- Classes: TestGdbRemote_qSupported(GdbRemoteTestCaseBase).
- Functions/methods: get_qSupported_dict, test_qSupported_returns_known_stub_features, test_qSupported_auvx, test_qSupported_libraries_svr4, test_qSupported_siginfo_read, test_qSupported_QPassSignals, test_qSupported_fork_events, test_qSupported_fork_events_without_multiprocess, test_qSupported_vfork_events, test_qSupported_vfork_events_without_multiprocess, test_qSupported_memory_tagging.
- Key helper calls observed: build, set_inferior_startup_launch, prep_debug_monitor_and_inferior, add_qSupported_packets, expect_gdbremote_sequence, assertIsNotNone, parse_qSupported_response, get_qSupported_dict, assertGreater, len, assertEqual, get, getPlatform, add_test_categories, and 1 more.

## Control Flow
- Build/setup methods prepare an inferior, packet log lines are appended to `test_sequence`, and `expect_gdbremote_sequence()` validates the remote-protocol dialogue.
- The test builds local fixtures through `self.build()` before launching, attaching, or loading the resulting binary.
- LLDB command execution flows through `runCmd`/`expect`, then assertions compare command output, process status, or captured values.

## Dependencies
- Imports: gdbremote_testcase, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test.lldbdwarf.
- Decorators/conditions: add_test_categories(['fork']), skipIfRemote.
- Depends on the LLDB test runner conventions for build directories, platform selection, and assertion reporting.

## Integration Points
- Integrates with `GdbRemoteTestCaseBase`, which supplies debug-monitor connection, packet sequencing, inferior setup, and response parsers.

## Risks
- Primary risk is harness drift: helper names, build variables, or expected LLDB output can change outside this file.

## Test and Build Signals
- Discovered by the LLDB API suite as 10 test method(s).
- Successful `self.build()` and subsequent process launch/attach are required build signals.
- Assertions and `expect` calls provide pass/fail signals at runtime.
