# Research: sources/llvm-project/lldb/test/API/commands/watchpoints/unaligned-watchpoint/Makefile

## Purpose
This makefile selects the C fixture for unaligned watchpoint testing.

## Important APIs/Data Structures
The file defines `C_SOURCES := main.c` and includes shared LLDB `Makefile.rules`.

## Control Flow
The test harness compiles `main.c`, then the Python test sets a watchpoint on a byte within a wider integer storage unit.

## Dependencies
Depends on adjacent `main.c` and shared LLDB make rules.

## Integration Points
Used by `TestUnalignedWatchpoint.py` to validate mapping hardware trap addresses back to the intended unaligned watched byte.

## Risks
- Altering the selected source would remove the union-based unaligned scenario.
- Compiler or ABI changes can influence the generated store width, which is central to the test.

## Test and Build Signals
- C build succeeds.
- Runtime watchpoint hit validation is performed by the Python test.
