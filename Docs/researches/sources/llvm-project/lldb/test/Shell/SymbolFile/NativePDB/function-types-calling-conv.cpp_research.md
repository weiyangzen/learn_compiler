# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/function-types-calling-conv.cpp

## Purpose
This test verifies NativePDB function pointer type rendering preserves 32-bit Windows calling convention attributes.

## Important APIs/data structures
The source defines `StdcallFn`, `FastcallFn`, `ThiscallFn`, `CdeclFn`, and `VectorcallFn`, then stores pointers to them in globals checked by LLDB.

## Control flow
It compiles for `i386-windows-msvc`, links to a PDB, and runs `Inputs/function-types-calling-conv.lldbinit`.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It targets CodeView calling convention decoding, Clang function type attributes, and variable display for function pointers.

## Risks
Calling convention attributes are architecture-sensitive; losing them can make expression calls or type displays ABI-wrong.

## Test/build signals
Expected output includes `__attribute__((stdcall))`, `fastcall`, `thiscall`, no attribute for cdecl, and `vectorcall` on the corresponding function pointer variables.
