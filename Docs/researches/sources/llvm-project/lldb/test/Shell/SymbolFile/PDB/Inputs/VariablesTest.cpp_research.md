# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/VariablesTest.cpp

## Purpose
Input fixture for PDB variable tests covering globals, static/class variables, parameters, locals, typedef-backed variables, and enum constants.

## Important APIs/Data Structures
Defines `IntTypedef`, an enum with constants, `Class` with constructor and method, a global `ClassVar`, function `f` with parameters, and `main`.

## Control Flow
The parent test compiles the declarations and stops in functions to query global, parameter, and local variables through PDB debug info.

## Dependencies
Depends on C++ compilation and PDB variable/type emission.

## Integration Points
Supports LLDB/PDB variable lookup, scope handling, typedef association, enum constant visibility, and class variable display.

## Risks
Unused variables can be omitted depending on build flags. Constructor and method names can affect symbol lookup expectations.

## Test/Build Signals
No local RUN lines; parent FileCheck assertions validate variable discovery and display.
