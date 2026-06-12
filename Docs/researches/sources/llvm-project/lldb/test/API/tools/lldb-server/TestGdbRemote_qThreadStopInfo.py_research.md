# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemote_qThreadStopInfo.py

## Purpose
Exercises per-thread stop info queries for multi-thread stops and interrupt behavior.

## Important APIs/Data Structures
Classes: `TestGdbRemote_qThreadStopInfo` extends `gdbremote_testcase.GdbRemoteTestCaseBase` with methods `gather_stop_replies_via_qThreadStopInfo, test_qThreadStopInfo_works_for_multiple_threads, test_qThreadStopInfo_only_reports_one_thread_stop_reason_during_interrupt`.
Key harness calls: `add_log_lines`, `build`, `expect_gdbremote_sequence`, `prep_debug_monitor_and_inferior`, `set_inferior_startup_launch`.
Decorators/constraints: `@expectedFailureAll(oslist=['freebsd'], bugnumber='llvm.org/pr48418')`, `@expectedFailureAll(oslist=['windows'])`, `@expectedFailureNetBSD`, `@skipIfNetBSD`.

## Control Flow
Test methods `test_qThreadStopInfo_works_for_multiple_threads, test_qThreadStopInfo_only_reports_one_thread_stop_reason_during_interrupt` drive setup/build, packet or DAP requests, and assertions. Helpers `gather_stop_replies_via_qThreadStopInfo` centralize repeated setup or validation.

## Dependencies
- `gdbremote_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Known platform failures indicate behavior is not uniform across targets. Raw packet regexes are sensitive to protocol formatting and ordering changes. Thread scheduling may affect event order or selected thread assertions.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
