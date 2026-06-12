# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/typedefs.cpp

## Purpose
Tests NativePDB AST dump reconstruction for typedefs and using aliases across namespaces, classes, templates, anonymous namespaces, arrays, references, and function pointers.

## Important APIs/Data Structures
Defines namespace typedefs, `C<T>::ClassTypedef`, alias templates, anonymous-namespace aliases, `IntTypedef`, `ULongArrayTypedef`, `RefTypedef`, function-pointer typedefs, and `main`.

## Control Flow
The file is built with clang-cl and nodefaultlib, then `lldb-test symbols -dump-ast` emits declarations for FileCheck.

## Dependencies
Requires `system-windows`, `%build`, clang-cl, `lldb-test`, and FileCheck. It depends on CodeView typedef and LF_MODIFIER/LF_POINTER style records.

## Integration Points
Covers NativePDB alias import into clang AST, namespace/class ownership, template alias resolution, and complex function-pointer type spelling.

## Risks
Alias cycles, anonymous namespace naming, array extents, reference qualifiers, and variadic function pointers are all sensitive to AST printing changes.

## Test/Build Signals
Passing output includes the expected typedef and using declarations in the dumped AST. Local directives include: // REQUIRES: system-windows; // RUN: %build --compiler=clang-cl --nodefaultlib -o %t.exe -- %s; // RUN: lldb-test symbols -dump-ast %t.exe | FileCheck %s The file contains 15 CHECK-related assertion line(s).
