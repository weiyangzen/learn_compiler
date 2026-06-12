# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteProcessInfo.py

## Purpose
Checks `qProcessInfo` keys for launched and attached inferiors across llgs/debugserver expectations.

## Important APIs/Data Structures
Classes: `TestGdbRemoteProcessInfo` extends `gdbremote_testcase.GdbRemoteTestCaseBase` with methods `test_qProcessInfo_returns_running_process, test_attach_commandline_qProcessInfo_reports_correct_pid, test_qProcessInfo_reports_valid_endian, qProcessInfo_contains_keys, qProcessInfo_does_not_contain_keys, test_qProcessInfo_contains_cputype_cpusubtype, test_qProcessInfo_contains_triple_ppid, test_qProcessInfo_does_not_contain_triple, test_qProcessInfo_does_not_contain_cputype_cpusubtype`.
Key harness calls: `build`, `expect_gdbremote_sequence`, `prep_debug_monitor_and_inferior`, `set_inferior_startup_attach`.
Decorators/constraints: `@add_test_categories(['debugserver'])`, `@add_test_categories(['llgs'])`.

## Control Flow
Test methods `test_qProcessInfo_returns_running_process, test_attach_commandline_qProcessInfo_reports_correct_pid, test_qProcessInfo_reports_valid_endian, test_qProcessInfo_contains_cputype_cpusubtype, test_qProcessInfo_contains_triple_ppid, test_qProcessInfo_does_not_contain_triple, test_qProcessInfo_does_not_contain_cputype_cpusubtype` drive setup/build, packet or DAP requests, and assertions. Helpers `qProcessInfo_contains_keys, qProcessInfo_does_not_contain_keys` centralize repeated setup or validation.

## Dependencies
- `gdbremote_testcase`
- `lldbgdbserverutils`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Behavior depends on LLDB test harness helpers and protocol response shape remaining stable.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
