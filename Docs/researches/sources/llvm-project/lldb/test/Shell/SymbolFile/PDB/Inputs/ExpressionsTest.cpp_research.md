# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/ExpressionsTest.cpp

## Purpose
Input fixture for expression evaluation with PDB symbols and nested namespaces.

## Important APIs/Data Structures
Defines `N0::N1::sum(char*, int)` and `main`, with a buffer-style parameter and size argument.

## Control Flow
The parent debugger session can stop in or near `main`, resolve `N0::N1::sum`, and evaluate expressions involving namespaced functions and character buffers.

## Dependencies
Depends on C++ compilation and standard language constructs only.

## Integration Points
Feeds LLDB expression tests for namespace lookup and function calls with PDB debug info.

## Risks
Function inlining or removal could hide `sum` if build flags change. Namespace spelling is part of the lookup contract.

## Test/Build Signals
No local RUN lines; parent expression tests provide the build and FileCheck assertions.
