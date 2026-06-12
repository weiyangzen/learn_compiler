# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/c-calling-conventions.cpp

## Purpose
This test checks NativePDB function symbol demangling and calling-convention handling for x86 and x86-64 Windows builds.

## Important APIs/data structures
It defines functions using `__cdecl`, `__stdcall`, `__fastcall`, and `__vectorcall`, including names with leading underscores, plus `main`.

## Control flow
The file is built once as 32-bit and once as 64-bit using `%build --compiler=clang-cl`, and `lldb-test symbols` output is checked with architecture-specific prefixes.

## Dependencies
It requires `lld`, target x86 or x86_64 support, `%build`, clang-cl, `lldb-test`, and `FileCheck`.

## Integration points
It covers NativePDB symbol demangling, calling convention attributes, architecture-specific decorated names, and function listing.

## Risks
Calling convention decoration differs sharply between x86 and x64; one demangling rule can accidentally break the other.

## Test/build signals
Expected checks include common demangled names like `FuncCCall`, vectorcall names with `@@0`, x86 decorated `_FuncStdCall@0`, and architecture-specific variants.
