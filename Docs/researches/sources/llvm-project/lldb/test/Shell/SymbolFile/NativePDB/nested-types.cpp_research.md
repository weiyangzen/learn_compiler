# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/nested-types.cpp

## Purpose
Verifies NativePDB reconstruction of nested types, aliases, anonymous types, and template-related nested declarations.

## Important APIs/Data Structures
Defines `S` with nested struct, enum, and typedef; `T` with nested aliases and nested struct aliases; anonymous struct aliases; class template `U`; and aliases such as `NST`, `W`, and `X`.

## Control Flow
The file is compiled with static constants preserved, linked with a PDB, and LLDB runs `Inputs/nested-types.lldbinit`. FileCheck validates target-variable/type output and AST-like nested declarations.

## Dependencies
Requires `lld`, `x86`, `clang_cl`, `lld-link`, LLDB, FileCheck, and the companion command script. It depends on CodeView records for nested UDTs and type aliases.

## Integration Points
Covers NativePDB to clang AST import for nested declarations, C++ using aliases, enum classes, anonymous records, and template instantiations.

## Risks
Nested type ownership is easy to lose when PDB records are referenced out of declaration order. Alias targets and anonymous records may print differently if AST recovery changes.

## Test/Build Signals
Passing means LLDB can query and print the expected nested type names, aliases, variables, and declarations. Local directives include: // REQUIRES: lld, x86; // RUN: %clang_cl --target=x86_64-windows-msvc -Od -Z7 \; // RUN:   -Xclang -fkeep-static-consts -c /Fo%t.obj -- %s; // RUN: lld-link -debug:full -nodefaultlib -entry:main %t.obj -out:%t.exe -pdb:%t.pdb; // RUN: %lldb -f %t.exe -s \; plus 1 more directive(s). The file contains 92 CHECK-related assertion line(s).
