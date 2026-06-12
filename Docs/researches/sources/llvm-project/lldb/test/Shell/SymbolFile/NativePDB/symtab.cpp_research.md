# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/symtab.cpp

## Purpose
Compares LLDB symtab output for NativePDB and non-native PDB reader settings on templated and namespaced C++ symbols.

## Important APIs/Data Structures
Defines `A`, namespace `ns`, template `B<T>::C`, `Dyn` with custom new/delete, globals, functions, and a `main` that references template instantiations and member functions.

## Control Flow
The file is built with clang-cl, then `lldb-test symtab` is run twice with `LLDB_USE_NATIVE_PDB_READER=1` and `0`. FileCheck expects the same regex-selected symbol set.

## Dependencies
Requires `lld`, `x86`, `%build`, clang-cl, `lldb-test`, FileCheck, and PDB support for both reader configurations.

## Integration Points
Exercises symbol-table population from PDB, name demangling, template symbol discovery, namespace scoping, and parity between PDB readers.

## Risks
Template names, allocation operators, and reader-specific filtering can diverge. Since both reader modes share checks, differences show up as missing or extra symtab entries.

## Test/Build Signals
Passing means both environment settings produce the expected symbols for functions, templates, globals, and operators. Local directives include: // REQUIRES: lld, x86; // RUN: %build --compiler=clang-cl --arch=64 --nodefaultlib -o %t.exe -- %s; // RUN: env LLDB_USE_NATIVE_PDB_READER=1 lldb-test symtab %t.exe --find-symbols-by-regex=".*" | FileCheck %s; // RUN: env LLDB_USE_NATIVE_PDB_READER=0 lldb-test symtab %t.exe --find-symbols-by-regex=".*" | FileCheck %s The file contains 15 CHECK-related assertion line(s).
