# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/tools/lldb-server/fork_testbase.py

## Purpose

`fork_testbase.py` defines shared gdb-remote protocol test logic for `lldb-server` fork and vfork event handling.

## Important APIs and Data Structures

- `GdbRemoteForkTestBase` extends `gdbremote_testcase.GdbRemoteTestCaseBase`.
- Regex fields capture fork stop packets in stop-all and nonstop modes: `fork_regex`, `fork_regex_nonstop`, `fork_capture`, `stop_regex_base`, and `stop_regex`.
- High-level test flows include `start_fork_test`, `fork_and_detach_test`, `fork_and_follow_test`, `detach_all_test`, `vkill_test`, and `resume_one_test`.

## Control Flow

`start_fork_test` builds the inferior, prepares the debug monitor, advertises `multiprocess+` and `<variant>-events+`, verifies qSupported, continues the inferior, and captures parent/child PID/TID pairs from the fork event. Subsequent helpers script gdb-remote packet sequences to detach children or parents, follow the child, detach all processes, kill one or both processes, or resume selected parent/child processes in a specified order.

## Dependencies

The file depends on sibling `gdbremote_testcase` and its sequence-building APIs: `build`, `prep_debug_monitor_and_inferior`, `add_qSupported_packets`, `expect_gdbremote_sequence`, `reset_test_sequence`, and `test_sequence.add_log_lines`.

## Integration Points

It is a reusable base for concrete lldb-server fork/vfork tests. It directly models gdb-remote packets such as `qSupported`, `QNonStop`, `c`, `vStopped`, `D`, `qC`, `Hg`, `Hc`, `vKill`, and `vCont`, connecting protocol behavior to LLDB server process-management expectations.

## Risks

The regexes are coupled to exact stop-packet forms and multiprocess PID/TID spelling. Nonstop and stop-all paths differ subtly, so a protocol change can break only one mode. The helpers assume fork-event support is advertised and that packet order is deterministic enough for scripted expectations.

## Test/Build Signals

Successful tests capture valid parent and child PID/TID values, receive expected `OK` or `Eff` responses for selected processes after detach/kill, and observe stop or exit packets in the requested resume order. Build signals come from the inferior built by `self.build()` before protocol interaction begins.
