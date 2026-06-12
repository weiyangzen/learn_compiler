# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/multi_watchpoint_slots/Makefile

## Purpose
This makefile selects `main.c` as the inferior program for the multi-watchpoint-slot test.

## Important APIs/Data Structures
The important build variable is `C_SOURCES := main.c`; shared LLDB build behavior is imported with `include Makefile.rules`.

## Control Flow
The LLDB API test harness reads the source variable, compiles the C fixture, and then runs the Python test against the produced executable.

## Dependencies
Depends on the shared LLDB test `Makefile.rules` and the adjacent `main.c` fixture.

## Integration Points
Used by `TestWatchpointMultipleSlots.py`, which requires a C inferior with byte-level writes in a single word-sized area.

## Risks
- Changing `C_SOURCES` would disconnect the test from the intended byte-array fixture.
- Removing `Makefile.rules` would bypass standard LLDB test build settings.

## Test and Build Signals
- The build signal is successful C compilation of `main.c` under dotest.
- The runtime signal is supplied by the Python test's watchpoint creation and hit-count checks.
