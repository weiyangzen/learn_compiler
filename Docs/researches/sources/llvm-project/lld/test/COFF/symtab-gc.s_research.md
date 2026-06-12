# Research: sources/llvm-project/lld/test/COFF/symtab-gc.s

## Purpose
Checks that garbage-collected import references do not leave stale import-table entries in the final executable.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -dll -implib`, `lld-link -opt:ref -debug:dwarf`, `llvm-readobj --coff-imports`, COMDAT sections, and import thunks.

## Control Flow
A DLL/import library exporting `f` is built. The main object contains a live `main` COMDAT and a discarded `stripped` COMDAT that calls `__imp_f`; linking with GC should remove the import dependency.

## Dependencies
Depends on import library resolution, section GC, COMDAT liveness, and import table generation.

## Integration Points
Covers the transition from symbol resolution to dead-stripping and final import directory emission.

## Risks
Stale imports can create unnecessary runtime DLL dependencies or expose discarded code references.

## Test/Build Signals
The import dump must not contain `Symbol: f`.
