# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteExpeditedRegisters.py

## Purpose
Checks expedited register fields in stop replies, including duplicates and generic pc/fp/sp/vg expectations.

## Important APIs/Data Structures
Classes: `TestGdbRemoteExpeditedRegisters` extends `gdbremote_testcase.GdbRemoteTestCaseBase` with methods `gather_expedited_registers, stop_notification_contains_generic_register, test_stop_notification_contains_any_registers, test_stop_notification_contains_no_duplicate_registers, test_stop_notification_contains_pc_register, test_stop_notification_contains_fp_register, test_stop_notification_contains_sp_register, test_stop_notification_contains_vg_register`.
Key harness calls: `add_log_lines`, `build`, `expect_gdbremote_sequence`, `prep_debug_monitor_and_inferior`, `set_inferior_startup_launch`.
Decorators/constraints: `@skipIf(archs=no_match(['aarch64']))`, `@skipIf(oslist=no_match(['linux']))`, `@skipIf(triple='^powerpc64')`.

## Control Flow
Test methods `test_stop_notification_contains_any_registers, test_stop_notification_contains_no_duplicate_registers, test_stop_notification_contains_pc_register, test_stop_notification_contains_fp_register, test_stop_notification_contains_sp_register, test_stop_notification_contains_vg_register` drive setup/build, packet or DAP requests, and assertions. Helpers `gather_expedited_registers, stop_notification_contains_generic_register` centralize repeated setup or validation.

## Dependencies
- `gdbremote_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `os` filesystem/process helpers
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Raw packet regexes are sensitive to protocol formatting and ordering changes.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
