# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemote_vCont.py

## Purpose
Checks advertised `vCont` modes and stepping/resume behavior through `vCont` packets.

## Important APIs/Data Structures
Classes: `TestGdbRemote_vCont` extends `gdbremote_testcase.GdbRemoteTestCaseBase` with methods `vCont_supports_mode, test_vCont_supports_c, test_vCont_supports_C, test_vCont_supports_s, test_vCont_supports_S, test_vCont_supports_t, test_single_step_only_steps_one_instruction_with_Hc_vCont_s, test_single_step_only_steps_one_instruction_with_vCont_s_thread`.
Key harness calls: `build`, `expect_gdbremote_sequence`, `prep_debug_monitor_and_inferior`, `set_inferior_startup_launch`.
Decorators/constraints: `@add_test_categories(['llgs'])`, `@skipIf(triple='^mips')`, `@skipIfWindows`.

## Control Flow
Test methods `test_vCont_supports_c, test_vCont_supports_C, test_vCont_supports_s, test_vCont_supports_S, test_vCont_supports_t, test_single_step_only_steps_one_instruction_with_Hc_vCont_s, test_single_step_only_steps_one_instruction_with_vCont_s_thread` drive setup/build, packet or DAP requests, and assertions. Helpers `vCont_supports_mode` centralize repeated setup or validation.

## Dependencies
- `gdbremote_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Platform-specific behavior is explicitly skipped or constrained, especially on Windows. Thread scheduling may affect event order or selected thread assertions.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Success is determined by unittest-style assertions on protocol responses, events, stdout, or packet captures.
- Decorators encode platform/category expectations for the test runner.
