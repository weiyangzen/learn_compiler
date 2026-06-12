# Research: sources/llvm-project/lldb/test/API/tools/lldb-server/TestGdbRemoteSingleStep.py

## Purpose
Ensures a single-step packet advances only one instruction on supported targets.

## Important APIs/Data Structures
Classes: `TestGdbRemoteSingleStep` extends `gdbremote_testcase.GdbRemoteTestCaseBase` with methods `test_single_step_only_steps_one_instruction_with_s`.
Key harness calls: `build`, `set_inferior_startup_launch`.
Decorators/constraints: `@skipIf(triple='^mips')`, `@skipIfWindows`.

## Control Flow
Test methods `test_single_step_only_steps_one_instruction_with_s` drive setup/build, packet or DAP requests, and assertions. 

## Dependencies
- `gdbremote_testcase`
- `lldbsuite.test.decorators`
- `lldbsuite.test.lldbtest`
- `lldb`
- `re` regular expression matching

## Integration Points
Integrates with `lldb-server`/debugserver through `GdbRemoteTestCaseBase` packet transcripts, startup helpers, and `expect_gdbremote_sequence` validation.

## Risks
Platform-specific behavior is explicitly skipped or constrained, especially on Windows.

## Test and Build Signals
- Invokes the LLDB test build/launch path for local artifacts.
- Decorators encode platform/category expectations for the test runner.
