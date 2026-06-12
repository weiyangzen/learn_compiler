# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/step_over_watchpoint/Makefile

## Purpose
This makefile selects the C fixture for stepping over read and write watchpoints.

## Important APIs/Data Structures
The important build variable is `C_SOURCES := main.c`; shared LLDB build behavior is provided by `include Makefile.rules`.

## Control Flow
The LLDB harness compiles `main.c`, then `TestStepOverWatchpoint.py` uses SB stepping APIs against the executable.

## Dependencies
Depends on adjacent `main.c` and shared LLDB make rules.

## Integration Points
Supports the step-over watchpoint tests, which require source markers and globals defined in the C file.

## Risks
- Changing the source variable would break the test's source-marker references.
- Build-rule changes can affect debug info and stepping fidelity.

## Test and Build Signals
- C fixture builds under dotest.
- Runtime stepping and watchpoint validation occurs in the Python test.
