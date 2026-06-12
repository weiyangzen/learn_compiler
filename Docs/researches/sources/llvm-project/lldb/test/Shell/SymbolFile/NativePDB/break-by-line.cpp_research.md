# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/break-by-line.cpp

## Purpose
This test verifies setting a breakpoint by source file and line using NativePDB line information.

## Important APIs/data structures
The source defines `NS::NamespaceFn(int)` and `main`; the target breakpoint is in `NamespaceFn`.

## Control flow
The file is compiled and linked with a PDB, then LLDB runs `Inputs/break-by-line.lldbinit` to set a file/line breakpoint.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It targets NativePDB line-table parsing, file-name matching, namespace-qualified function display, and breakpoint resolver behavior.

## Risks
Line-table offsets, source basename matching, or namespace demangling can cause the breakpoint to miss or report the wrong function.

## Test/build signals
Expected output shows `break set -f break-by-line.cpp -l 15` resolving to `int NS::NamespaceFn(int)` at `break-by-line.cpp:15`.
