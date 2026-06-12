# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/function-types-builtins.cpp

## Purpose
This test verifies NativePDB rendering of function pointer/reference types involving builtin argument and return types.

## Important APIs/data structures
It defines helper template `MakeResult`, functions `nullary`, `unary`, `binary`, `varargs`, and many globals whose types are function pointers or references over builtin types. `_fltused` is supplied for MSVC floating-point linkage.

## Control flow
The file is compiled with clang-cl and linked to a PDB. LLDB runs `Inputs/function-types-builtins.lldbinit` to display globals and check their function type spellings.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It targets NativePDB function type parsing, builtin type mapping, pointer/reference qualifiers, varargs spelling, and value display for function-typed globals.

## Risks
Builtin type codes and function modifiers can be mis-mapped, producing wrong signatures even when addresses resolve correctly.

## Test/build signals
Expected checks include many lines like `(void (*)(bool)) aa = ...`, validating exact function pointer spellings for each builtin combination.
