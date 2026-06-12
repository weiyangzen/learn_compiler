# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/UdtLayoutTest.cpp

## Purpose
Input fixture for user-defined type layout tests, especially unions, access control, templates, virtual bases, and nested lists.

## Important APIs/Data Structures
Defines `A` with a union-like member path, template base `B<N>`, class `C` with virtual and nonvirtual inheritance, and nested `List` structures.

## Control Flow
Constructors and `main` force instantiation and emission of the UDT layouts for parent tests to inspect through LLDB.

## Dependencies
Depends on C++ compiler layout and PDB debug type emission.

## Integration Points
Feeds LLDB/PDB layout tests for field offsets, base-class layout, virtual base metadata, access sections, and nested class layout.

## Risks
ABI layout rules and compiler optimizations are central. If classes are not used enough, required debug records may be incomplete.

## Test/Build Signals
No local RUN lines; parent tests compare layout recovered from the PDB.
