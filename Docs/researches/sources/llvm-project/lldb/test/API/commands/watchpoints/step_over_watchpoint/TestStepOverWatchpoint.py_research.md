# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/step_over_watchpoint/TestStepOverWatchpoint.py

## Purpose
This LLDB API test validates that stepping over code which triggers read or write watchpoints reports the watchpoint and then completes the step plan correctly.

## Important APIs/Data Structures
The main class is `TestStepOverWatchpoint`. It uses `lldbutil.run_to_source_breakpoint`, `SBThread.StepOver`, `SBThread.StepInstruction`, `SBFrame.FindValue`, `SBValue.Watch`, `SBError`, stop-reason assertions, and helper `step_inst_for_watchpoint`.

## Control Flow
Each test builds and runs to a source marker, disables the breakpoint, finds the watched global, installs either a read or write watchpoint, steps over the call, expects a watchpoint stop, continues until the step-over plan completes, then instruction-steps within the same source line and asserts exactly one watchpoint hit occurs.

## Dependencies
Depends on `lldb`, LLDB decorators, `TestBase`, `lldbutil`, and the adjacent C fixture.

## Integration Points
Integrated as a basic-process watchpoint test. It relies on source comments in `main.c` and on LLDB's SB stepping/watchpoint APIs rather than only command-line assertions.

## Risks
- macOS versions before 14.4 are skipped because the kernel disables watchpoints over instruction step.
- Exact stop descriptions such as `watchpoint 1` and `step over` are part of the contract.
- Stepping behavior can vary with compiler output and debug info.

## Test and Build Signals
- C build succeeds.
- `SBValue.Watch` succeeds for read and write cases.
- Stop reasons transition through watchpoint and step-plan completion as expected.
