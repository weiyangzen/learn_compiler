# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/nested-blocks-same-address.s

## Purpose
Tests NativePDB nested lexical block reconstruction when multiple block scopes share the same code address.

## Important APIs/Data Structures
The assembly defines `func` and `main` plus CodeView lexical block, local variable, and line records. The LLDB command under test is `image lookup -a 0x14000103c -v`.

## Control Flow
`llvm-mc` assembles the Windows object, `lld-link` produces a PDB executable at a fixed base, and LLDB looks up a specific address with verbose output. FileCheck validates nested block and variable information at that address.

## Dependencies
Requires `lld`, `x86`, `llvm-mc`, `lld-link`, LLDB, and FileCheck. Debug metadata is encoded directly in the assembly.

## Integration Points
Exercises NativePDB lexical block nesting, same-address range handling, variable scoping, and verbose symbol-context printing.

## Risks
Blocks with identical start addresses can be incorrectly collapsed or ordered, causing variables to appear in the wrong scope. Fixed-address expectations also depend on stable assembly layout.

## Test/Build Signals
Passing output reports the expected symbol context and nested block variables for address `0x14000103c`. Local directives include: # REQUIRES: lld, x86; # RUN: llvm-mc -triple=x86_64-windows-msvc --filetype=obj %s > %t.obj; # RUN: lld-link /debug:full /nodefaultlib /entry:main %t.obj /out:%t.exe /base:0x140000000; # RUN: %lldb -f %t.exe -o "image lookup -a 0x14000103c -v" -o "exit" | FileCheck %s The file contains 14 CHECK-related assertion line(s).
