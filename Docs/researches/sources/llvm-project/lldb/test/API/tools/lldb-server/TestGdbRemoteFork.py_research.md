# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteFork.py

## Purpose
Exercises multiprocess fork/vfork support in lldb-server using raw GDB remote packets for follow/detach/kill/resume, thread selection, memory/register access, qC, and T packets.

## Important APIs/Data Structures
Classes: `TestGdbRemoteFork` extends `GdbRemoteForkTestBase` with methods `setUp, test_fork_multithreaded, test_fork, test_vfork, test_fork_follow, test_vfork_follow, test_select_wrong_pid, test_detach_current, test_detach_all, test_kill_all, test_vkill_child, test_vkill_parent, test_vkill_both, test_vCont_two_processes, test_vCont_all_processes_explicit, test_vCont_all_processes_implicit, test_threadinfo, test_memory_read_write, test_register_read_write, test_qC, test_T`.
Key harness calls: `add_log_lines`, `build`, `expect_gdbremote_sequence`, `prep_debug_monitor_and_inferior`.
Decorators/constraints: `@add_test_categories(['fork'])`.

## Control Flow
Tests inherit fork orchestration from `GdbRemoteForkTestBase`, then append expected packet transcripts to `test_sequence` and validate them with `expect_gdbremote_sequence`; several cases capture pids/tids from stop replies before issuing targeted packets.

## Dependencies
- `fork_testbase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Fork behavior is OS and architecture dependent; packet ordering, pid/tid encoding, stop reasons, and multi-process resume restrictions are fragile under server changes.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
