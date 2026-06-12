# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/Inputs/find-variable-file-2.cpp

## Purpose
This tiny C++ fixture contributes a namespaced variable for tests that find variables by source file.

## Important APIs/Data Structures
It defines namespace `two` containing global `int foo`.

## Control Flow
There is no runtime control flow.

## Dependencies
It requires basic C++ namespace support and is expected to be compiled by a consuming test.

## Integration Points
The file gives LLDB symbol tests a positive variable occurrence in a distinct file, likely contrasted with sibling fixtures that should not contain the variable.

## Risks
Renaming the namespace or variable breaks source-file lookup expectations. Adding other globals can make file-based searches ambiguous.

## Test and Build Signals
No local RUN lines exist; consuming tests should find `two::foo` only for this file's debug context.
