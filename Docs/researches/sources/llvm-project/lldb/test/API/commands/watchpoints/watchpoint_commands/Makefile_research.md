# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/watchpoint_commands/Makefile

## Purpose
This makefile selects the C fixture for the watchpoint command behavior tests in the same directory.

## Important APIs/Data Structures
The file defines `C_SOURCES := main.c` and includes shared LLDB test `Makefile.rules`.

## Control Flow
The LLDB test harness compiles the C source named here, then the watchpoint command tests exercise create, delete, ignore, disable, and enable behavior against that executable.

## Dependencies
Depends on the adjacent `main.c` fixture and LLDB's shared make rules. The Python test file is not part of this work item, but this makefile is designed for that local command-test directory.

## Integration Points
Provides build configuration for watchpoint command tests that expect a C inferior with watchable variables and source markers.

## Risks
- If `main.c` is missing or changed incompatibly, command tests in this directory will fail at build or line lookup time.
- Shared rule changes can affect debug info quality and watchpoint command behavior.

## Test and Build Signals
- C build succeeds through dotest.
- Runtime command assertions are supplied by the local watchpoint command test suite.
