# Research: sources/icecream/tests/debug-gdb.txt

## Purpose
This file is a scripted GDB command sequence for a debug-info regression test.

## Important APIs/Data Structures
- Commands: `start`, `list main,main`, `step`, and `print debugObject.debugMember`.

## Control Flow
- GDB starts the program, lists the `main` function region, steps into execution, and prints a struct member expected to be present in debug info.

## Dependencies
- Designed to run against `debug.cpp` or similar debug fixtures built with symbols.
- Requires GDB or a compatible debugger command interpreter.

## Integration Points
- Complements `debug.cpp` and `debug/debug2.cpp` by checking source/line and variable visibility.

## Risks
- Scripted debugger tests can be brittle across GDB versions or source-path layouts.

## Test/Build Signals
- Successful execution indicates usable debug symbols and source mapping for the compiled test binary.
