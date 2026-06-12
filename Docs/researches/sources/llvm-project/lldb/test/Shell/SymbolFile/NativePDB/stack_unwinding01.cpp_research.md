# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/stack_unwinding01.cpp

## Purpose
Tests stack unwinding and argument display with NativePDB symbols on Windows.

## Important APIs/Data Structures
Defines `Struct` with `simple_method(int,int)` and `main` that calls it. The method call supplies a simple stack frame with `this` and integer arguments.

## Control Flow
The file is built with clang-cl and nodefaultlib, LLDB sources `Inputs/stack_unwinding01.lldbinit`, stops in the method, and FileCheck validates frame and backtrace output.

## Dependencies
Requires `lld` and `target-windows`, `%build`, LLDB, FileCheck, and the companion command script.

## Integration Points
Connects NativePDB function/argument symbols with LLDB unwinding, frame naming, and method context display.

## Risks
Windows ABI details, frame-pointer behavior, and PDB argument locations can affect frame reconstruction. Name formatting for methods is also checked.

## Test/Build Signals
Passing output shows the expected stopped frame and backtrace entries for the method and caller. Local directives include: // REQUIRES: lld, target-windows; // RUN: %build --compiler=clang-cl --nodefaultlib -o %t.exe -- %s; // RUN: %lldb -f %t.exe -s \; // RUN:     %p/Inputs/stack_unwinding01.lldbinit 2>&1 | FileCheck %s The file contains 15 CHECK-related assertion line(s).
