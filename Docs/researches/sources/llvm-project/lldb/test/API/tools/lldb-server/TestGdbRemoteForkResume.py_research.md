# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteForkResume.py

## Purpose
Exercises fork/vfork parent and child resume ordering helpers for `c` and `vCont` packets.

## Important APIs/Data Structures
Classes: `TestGdbRemoteForkResume` extends `GdbRemoteForkTestBase` with methods `setUp, test_c_parent, test_c_child, test_c_parent_then_child, test_c_child_then_parent, test_c_interspersed, test_vCont_parent, test_vCont_child, test_vCont_parent_then_child, test_vCont_child_then_parent, test_vCont_interspersed`.
Decorators/constraints: `@add_test_categories(['fork'])`.

## Control Flow
Test methods `test_c_parent, test_c_child, test_c_parent_then_child, test_c_child_then_parent, test_c_interspersed, test_vCont_parent, test_vCont_child, test_vCont_parent_then_child, test_vCont_child_then_parent, test_vCont_interspersed` drive setup/build, packet or DAP requests, and assertions. Helpers `setUp` centralize repeated setup or validation.

## Dependencies
- `fork_testbase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Behavior depends on LLDB test harness helpers and protocol response shape remaining stable.

## Test and Build Signals
- Decorators encode platform/category expectations for the test runner.
