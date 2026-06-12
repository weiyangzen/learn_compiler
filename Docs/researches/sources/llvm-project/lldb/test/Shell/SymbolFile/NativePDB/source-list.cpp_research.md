# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/source-list.cpp

## Purpose
Checks source listing through LLDB for a NativePDB-backed executable.

## Important APIs/Data Structures
Defines a short `main(int,char**)` with simple statements; the LLDB behavior under test is source display from PDB line tables through `Inputs/source-list.lldbinit`.

## Control Flow
The file is compiled with `clang_cl -Z7`, linked with a PDB, and LLDB executes a command script that lists source around breakpoints or line locations. FileCheck compares the displayed source lines.

## Dependencies
Requires `lld`, `x86`, `clang_cl`, `lld-link`, LLDB, FileCheck, and the companion command file.

## Integration Points
Exercises NativePDB compile-unit file paths, line table lookup, and LLDB source manager integration.

## Risks
Source path remapping, line-number drift, or changes in source-list formatting can break checks even though the program behavior is trivial.

## Test/Build Signals
Passing output shows the expected source lines from `source-list.cpp` in LLDB command output. Local directives include: // REQUIRES: lld, x86; // RUN: %clang_cl --target=x86_64-windows-msvc -Od -Z7 -c /Fo%t.obj -- %s; // RUN: lld-link -debug:full -nodefaultlib -entry:main %t.obj -out:%t.exe -pdb:%t.pdb; // RUN: %lldb -f %t.exe -s \; // RUN:     %p/Inputs/source-list.lldbinit | FileCheck %s The file contains 16 CHECK-related assertion line(s).
