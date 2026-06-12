# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/ClassLayoutTest.cpp

## Purpose
Input fixture for PDB class and C aggregate layout tests with forward declarations, typedefs, nested records, anonymous structs, linked-list shapes, and globals.

## Important APIs/Data Structures
Defines `Enum`, forward `Struct`, `StructTypedef`, `Complex`, `_List`, anonymous and typedefed structs, fields, arrays, pointers, and global variables.

## Control Flow
The file declares and defines a variety of record layouts, then uses globals to force emission of layout/type records for parent inspection.

## Dependencies
Depends on C/C++ record-layout emission by the PDB-producing compiler. It intentionally has no runtime dependencies.

## Integration Points
Feeds LLDB PDB tests that validate field offsets, type aliases, forward-declaration completion, and nested/anonymous record handling.

## Risks
Compiler layout policy, packing defaults, or unused-type elimination can affect emitted debug records. Parent tests may depend on exact field names and nesting.

## Test/Build Signals
No local RUN lines; success is observed when parent PDB layout checks can recover all intended records.
