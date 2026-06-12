# Research: sources/llvm-project/lld/test/COFF/Inputs/pdb-diff.cpp

## Purpose
Small C++ source used to build comparable PDBs with MSVC and lld. It creates a minimal program with `__purecall` and `main` for PDB diff tests.

## Important APIs/Data Structures
Defines global `void *__purecall = 0;` and `int main() { return 42; }`. Comments document `cl.exe /Z7` and `lld-link /debug` build commands.

## Control Flow
The file is compiled with debug info to an object/PDB using MSVC, then linked with lld to produce a second PDB for comparison. Runtime behavior is irrelevant beyond stable symbol/debug content.

## Dependencies
Depends on MSVC `cl.exe`, lld-link debug/PDB emission, and PDB comparison tools used by the parent test.

## Integration Points
Acts as source input for manual or lit-driven PDB diff workflows.

## Risks
Changing source lines changes debug line tables and PDB hashes. Removing `__purecall` may alter symbol streams being compared.

## Test/Build Signals
Expected signals are successful MSVC and lld builds and PDB diff output showing only accepted differences.

