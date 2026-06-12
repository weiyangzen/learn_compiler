# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/disassembly.cpp

## Purpose
This test verifies source-interleaved disassembly using NativePDB line information.

## Important APIs/data structures
The program defines `foo()` returning `42` and `main` calling `foo()` before returning `0`.

## Control flow
The file is compiled and linked with a PDB. LLDB runs `Inputs/disassembly.lldbinit`, requesting Intel-flavored mixed disassembly for `main`.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It covers NativePDB line tables, function boundary lookup, mixed source/assembly rendering, symbolized call targets, and Intel disassembly formatting.

## Risks
Line-table or address-range errors can make source lines disappear, shift prologue markers, or mislabel the call to `foo`.

## Test/build signals
Expected output shows source line `int main`, the `main` symbol, prologue instructions, a `call` annotated as `int foo(void) at disassembly.cpp:12`, and return instructions.
