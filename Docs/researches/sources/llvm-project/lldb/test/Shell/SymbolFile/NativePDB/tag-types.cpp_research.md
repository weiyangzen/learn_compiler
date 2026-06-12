# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/tag-types.cpp

## Purpose
NativePDB test for C++ tag types: structs, classes, unions, enums, access specifiers, fields, and inheritance-related layout details.

## Important APIs/Data Structures
Defines `Struct`, `Class`, `OneMember`, and additional tagged records/enums with members and access sections. The LLDB command script queries variables/types and checks printed declarations.

## Control Flow
The file is compiled with clang-cl `-GS- -Od -Z7`, linked with a PDB, and LLDB sources `Inputs/tag-types.lldbinit`. FileCheck validates type display and declaration structure.

## Dependencies
Requires `lld`, `x86`, `clang_cl`, `lld-link`, LLDB, FileCheck, and the companion command script.

## Integration Points
Exercises NativePDB record layout parsing, clang AST declaration construction, access control preservation, and LLDB type display for tag types.

## Risks
PDB record ordering, access-section mapping, and bit/exact layout printing can change outputs. A regression can misclassify class versus struct or drop fields.

## Test/Build Signals
Passing means all checked tag declarations and queried variables print with the expected type structure. Local directives include: // REQUIRES: lld, x86; // RUN: %clang_cl --target=x86_64-windows-msvc -GS- -Od -Z7 -c /Fo%t.obj -- %s; // RUN: lld-link -debug:full -nodefaultlib -entry:main %t.obj -out:%t.exe -pdb:%t.pdb; // RUN: %lldb -f %t.exe -s \; // RUN:     %p/Inputs/tag-types.lldbinit | FileCheck %s The file contains 101 CHECK-related assertion line(s).
