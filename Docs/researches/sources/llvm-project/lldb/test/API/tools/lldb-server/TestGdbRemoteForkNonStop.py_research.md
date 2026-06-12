# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteForkNonStop.py

## Purpose
Extends fork/vfork remote-protocol coverage to non-stop mode, including interspersed process resumes, detach/kill, and stdout collection.

## Important APIs/Data Structures
Classes: `TestGdbRemoteForkNonStop` extends `GdbRemoteForkTestBase` with methods `setUp, test_vfork_nonstop, test_fork_nonstop, test_fork_follow_nonstop, test_vfork_follow_nonstop, test_detach_all_nonstop, test_kill_all_nonstop, test_vkill_both_nonstop, test_c_interspersed_nonstop, test_vCont_interspersed_nonstop, get_all_output_via_vStdio, test_c_both_nonstop, test_vCont_both_nonstop, vCont_both_nonstop_test, test_vCont_both_implicit_nonstop, test_vCont_both_minus_one_nonstop`.
Key harness calls: `add_log_lines`, `expect_gdbremote_sequence`, `get_all_output_via_vStdio`, `get_raw_output_packet`.
Decorators/constraints: `@add_test_categories(['fork'])`.

## Control Flow
Uses the fork test base to start parent/child scenarios, enables non-stop packet expectations, issues `c`, `vCont`, `vStopped`, `vKill`, and `vStdio` sequences, and checks process-specific stop/exit notifications.

## Dependencies
- `fork_testbase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldbsuite.test.lldbutil`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Non-stop packet ordering is subtle and timing-dependent; output collection and process state transitions can differ by platform.

## Test and Build Signals
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
