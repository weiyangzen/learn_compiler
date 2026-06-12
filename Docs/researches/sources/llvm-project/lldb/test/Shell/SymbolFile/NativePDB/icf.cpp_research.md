# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/icf.cpp

## Purpose
Tests that NativePDB AST reconstruction preserves the correct lexical parent for functions and methods even when identical code folding merges bodies at link time.

## Important APIs/Data Structures
Defines `A::f1`, `B::f2`, namespace functions `N1::f3`, `N2::N3::f4`, and `N4::f3`/`N4::f2`, all intentionally returning the same expression. `main` references the symbols so they are emitted.

## Control Flow
The file is compiled with `-fno-addrsig`, linked with `-opt:icf`, and inspected through `lldb-test symbols --dump-ast`. FileCheck compares the dumped namespace and struct declarations rather than runtime behavior.

## Dependencies
Requires `lld`, `x86`, `clang_cl`, `lld-link`, `lldb-test`, and FileCheck. It relies on MSVC PDB records after linker identical-code folding.

## Integration Points
Covers the handoff between linker-folded symbol records, NativePDB parent context selection, and clang AST declaration placement in LLDB.

## Risks
If LLDB chooses context by folded address alone, methods with identical code can appear under the wrong class or namespace. The same base names in different scopes deliberately increase that risk.

## Test/Build Signals
Passing output is an AST dump containing `N1`, nested `N2::N3`, `N4`, `A`, and `B` declarations in the expected order. Local directives include: // REQUIRES: lld, x86; // RUN: %clang_cl --target=x86_64-windows-msvc -Od -Z7 -GS- -fno-addrsig -c /Fo%t.obj -- %s; // RUN: lld-link -opt:icf -debug:full -nodefaultlib -entry:main %t.obj -out:%t.exe -pdb:%t.pdb; // RUN: lldb-test symbols --dump-ast %t.exe | FileCheck %s The file contains 19 CHECK-related assertion line(s).
