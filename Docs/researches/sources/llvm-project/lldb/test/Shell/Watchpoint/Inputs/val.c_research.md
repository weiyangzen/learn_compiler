# Research: sources/llvm-project/lldb/test/Shell/Watchpoint/Inputs/val.c

## Purpose
Minimal C watchpoint fixture with repeated writes to one local integer.

## Important APIs/Data Structures
Defines `main` with local `val` and assignments `5`, `10`, `1`, followed by two increments.

## Control Flow
Parent tests stop at the `Break here` comment, set a watchpoint on `val`, and continue through a predictable sequence of writes.

## Dependencies
No includes or external dependencies beyond a C compiler and debugger support for local-variable watchpoints.

## Integration Points
Supports LLDB watchpoint tests for local stack variables, repeated hits, and value-change reporting.

## Risks
Optimization can keep `val` in a register or remove writes; parent build flags must preserve stack/debug locations.

## Test/Build Signals
No local RUN lines; parent tests provide the break/watch/continue checks.
