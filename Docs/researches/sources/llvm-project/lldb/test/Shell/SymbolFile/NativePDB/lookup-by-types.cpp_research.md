# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/lookup-by-types.cpp

## Purpose
Tests NativePDB type lookup and display for mutually referenced class types.

## Important APIs/Data Structures
Declares forward class `B`, class `A` containing a `B*`, and class `B` containing an `A*`, then `main` instantiates both. The command script queries type information.

## Control Flow
The `%build` wrapper builds the executable, LLDB sources `Inputs/lookup-by-types.lldbinit`, and FileCheck verifies type lookup results for the classes and members.

## Dependencies
Depends on `%build`, LLDB, FileCheck, and PDB type records emitted for C++ classes. No explicit platform requirement is in this file beyond the build substitution.

## Integration Points
Exercises NativePDB class type completion, forward declarations, pointer member types, and LLDB type lookup commands.

## Risks
Cyclic type references can expose incomplete type handling bugs. A reader that fails to resolve forward declarations may print incomplete or missing members.

## Test/Build Signals
Passing checks confirm LLDB can find the class types and print their reciprocal pointer fields. Local directives include: // RUN: %build -o %t.exe -- %s; // RUN: %lldb -f %t.exe -s \; // RUN:     %p/Inputs/lookup-by-types.lldbinit 2>&1 | FileCheck %s The file contains 14 CHECK-related assertion line(s).
