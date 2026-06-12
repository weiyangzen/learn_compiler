# Research: sources/llvm-project/lld/test/COFF/symtab-DefinedSynthetic.s

## Purpose
Ensures `DefinedSynthetic` symbols such as `__guard_fids_table` are written to the COFF symbol table when requested.

## Important APIs/Data Structures
`llvm-mc`, `lld-link -guard:cf -debug:symtab`, `llvm-readobj --symbols`, CFG metadata sections `.gfids$y`, `.giats$y`, `.gljmp$y`, and load-config symbols.

## Control Flow
The assembly enables Control Flow Guard via `@feat.00`, supplies guard metadata and a load config, links with debug symbol table emission, and checks for the synthetic guard table symbol in `.rdata`.

## Dependencies
Depends on CFG table synthesis, synthetic symbol modeling, and COFF symbol table writer support.

## Integration Points
Covers debug/symtab visibility for linker-created symbols that are also referenced by load-config data.

## Risks
Omitting synthetic symbols from the symbol table can break tooling that inspects CFG tables or resolves load-config references.

## Test/Build Signals
The readobj symbol dump must list `__guard_fids_table` with section `.rdata (2)`.
