# Research: sources/llvm-project/lldb/unittests/SymbolFile/PDB/Inputs/test-pdb.cpp

## Purpose
This source fixture provides the main compiland for the `test-pdb` executable/PDB used by PDB symbol and line-table tests.

## Important APIs/Data Structures
The file includes `test-pdb.h`, defines `int __cdecl _purecall(void)`, and defines `main`. The documented build commands use MSVC debug info and nodefaultlib linking.

## Control Flow
`_purecall` returns zero. `main` returns `foo(argc) + bar(argc)`, intentionally combining an inline header function with an out-of-line function defined in `test-pdb-alt.cpp`.

## Dependencies
It depends on `test-pdb.h` and a link-time definition of `bar` from `test-pdb-alt.cpp`. The `_purecall` stub helps satisfy minimal MSVC linking without the default runtime.

## Integration Points
The generated PDB gives tests a main source compiland, header inline records, a nested header chain, and a mangled `foo` symbol that `SymbolFilePDBTests` can resolve.

## Risks
Line-number-sensitive tests depend on this file's layout. Altering `main`, includes, or `_purecall` changes generated line tables and symbols.

## Test/Build Signals
Signals are successful MSVC fixture generation and PDB tests resolving compile units, line entries, and the demangled `int foo(int)` symbol.
