# Research: sources/llvm-project/lldb/test/Shell/Watchpoint/Inputs/main.cpp

## Purpose
C++ watchpoint input containing an aggregate local variable for field watchpoint tests.

## Important APIs/Data Structures
Defines `main` with anonymous local struct `MyAggregateDataType` containing integer fields `a`, `b`, and `c`, then prints a marker line.

## Control Flow
The parent debugger stops at the print line or nearby source marker and sets watchpoints on aggregate fields or memory ranges.

## Dependencies
Includes `<stdio.h>` and depends on normal C++ compilation.

## Integration Points
Supports LLDB watchpoint tests for aggregate locals, field offsets, and source-line breakpoint setup.

## Risks
The aggregate is uninitialized and only exists for debugger inspection; optimization can remove it unless parent flags preserve debug locals.

## Test/Build Signals
No local RUN lines; parent tests observe debugger watchpoint behavior.
