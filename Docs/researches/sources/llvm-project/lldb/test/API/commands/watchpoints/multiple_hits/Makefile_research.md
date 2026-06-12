# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/multiple_hits/Makefile

## Purpose
This makefile selects the C++ source used to test a single instruction triggering multiple watchpoints.

## Important APIs/Data Structures
The key build variable is `CXX_SOURCES := main.cpp`; `include Makefile.rules` imports the shared LLDB test build rules.

## Control Flow
The test harness compiles `main.cpp` as C++ and then `TestMultipleHits.py` launches the resulting inferior through the SB API.

## Dependencies
Depends on the adjacent `main.cpp` fixture and LLDB's shared `Makefile.rules`.

## Integration Points
Supports `TestMultipleHits.py`, which needs C++ features such as `alignas` and architecture-specific inline assembly.

## Risks
- Switching to C compilation would break `alignas` and the intended fixture semantics.
- Removing shared rules can change compiler flags and target setup.

## Test and Build Signals
- C++ compilation succeeds under dotest.
- Runtime validation occurs through the Python test's SB watchpoint checks.
