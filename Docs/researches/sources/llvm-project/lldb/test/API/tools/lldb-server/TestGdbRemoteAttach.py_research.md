# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteAttach.py

## Purpose
Tests attaching to an inferior via the GDB remote `vAttach` packet.

## Important APIs/Data Structures
Classes: `TestGdbRemoteAttach` extends `gdbremote_testcase.GdbRemoteTestCaseBase` with methods `test_attach_with_vAttach`.
Key harness calls: `add_log_lines`, `build`, `expect_gdbremote_sequence`, `prep_debug_monitor_and_inferior`, `set_inferior_startup_attach_manually`.

## Control Flow
Test methods `test_attach_with_vAttach` drive setup/build, packet or DAP requests, and assertions. 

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
Raw packet regexes are sensitive to protocol formatting and ordering changes.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
