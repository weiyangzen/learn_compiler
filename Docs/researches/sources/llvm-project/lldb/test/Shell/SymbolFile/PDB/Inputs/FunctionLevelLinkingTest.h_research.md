# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/FunctionLevelLinkingTest.h

## Purpose
Companion header for function-level linking tests, providing inline or header-defined functions consumed by the main fixture.

## Important APIs/Data Structures
Defines `bar()` and `baz()` returning simple constants or expressions.

## Control Flow
Included by the parent source so the compiler emits multiple small functions that can participate in function-level linking.

## Dependencies
Depends on inclusion from `FunctionLevelLinkingTest.cpp` or an equivalent parent source.

## Integration Points
Allows PDB tests to observe debug information for header-defined functions and COMDAT-style function placement.

## Risks
Changing definitions can affect whether functions are emitted separately. Header guards are absent because the fixture is narrow.

## Test/Build Signals
No local RUN lines; signals come from the parent executable and PDB inspection.
