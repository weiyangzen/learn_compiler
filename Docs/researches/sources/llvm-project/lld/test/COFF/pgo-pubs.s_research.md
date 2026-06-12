# Research: sources/llvm-project/lld/test/COFF/pgo-pubs.s

## Purpose
Ensures PGO and coverage helper symbols are filtered out of PDB public symbols while ordinary public functions remain.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -pdb -debug`, `llvm-pdbutil dump -publics`, `S_PUB32`, `__profd`, `__profc`, and `__covrec`.

## Control Flow
Assembly simplified from instrumented Clang output is linked with debug info. The PDB publics stream is checked to exclude profile and coverage data names before and after confirming `main` is present.

## Dependencies
Depends on COFF section naming for PGO data, PDB public-symbol collection, and x86_64 MSVC assembly.

## Integration Points
Connects compiler instrumentation metadata with LLD's decision about which symbols are useful public debugger entries.

## Risks
Leaking instrumentation internals into publics can bloat PDBs and degrade symbol lookup; over-filtering can hide user symbols.

## Test/Build Signals
FileCheck uses negative checks for `__profd`, `__profc`, and `__covrec` around a positive `S_PUB32 main` check.
