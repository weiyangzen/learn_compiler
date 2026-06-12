# Research: sources/llvm-project/lldb/test/Shell/ExecControl/StepIn/Inputs/aarch64_thunk.cc

## Purpose
Contains a call path suitable for AArch64 step-in thunk handling tests. It is part of the LLDB shell-test corpus and has 15 source line(s), so its value is in preserving a precise debugger scenario rather than implementing reusable product logic.

## Important APIs/Data Structures
Program symbols include functions `main`; types none found; globals none found.

## Control Flow
The compiled fixture enters `main`, performs the small call, allocation, signal, crash, or expression-visible state transition encoded in the file, and then stops or returns under LLDB control.

## Dependencies
host C/C++ compiler and LLDB lit build substitutions.

## Integration Points
Integrates with execution-control tests for stepping, stop hooks, breakpoints, and stopped-thread behavior.

## Risks
Compiler optimization, debug-info quality, platform ABI, signal behavior, or thread scheduling can affect where LLDB stops and what expressions see.

## Test and Build Signals
No direct `RUN` line is present; validation is indirect through tests that include or build this fixture.
