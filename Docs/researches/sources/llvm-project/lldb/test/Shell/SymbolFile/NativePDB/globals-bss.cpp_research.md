# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/globals-bss.cpp

## Purpose
This test verifies NativePDB lookup and display of a zero-initialized global variable located in the executable's BSS section.

## Important APIs/data structures
The program defines `int GlobalVariable = 0` and `main`. The test also checks executable sections with `llvm-readobj`.

## Control flow
The file is compiled with clang-cl, linked to a PDB, `llvm-readobj -S` confirms section layout, and LLDB runs `Inputs/globals-bss.lldbinit` to print the global.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `llvm-readobj`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It targets NativePDB global variable address resolution, BSS section handling, PE/COFF section parsing, and value-object display for zero-initialized data.

## Risks
Globals in BSS can be missed if LLDB expects file-backed data only, or their addresses can be wrong if section contributions are mishandled.

## Test/build signals
Expected output includes `(int) GlobalVariable = 0`, and the section check verifies the binary contains the expected BSS-style section information.
