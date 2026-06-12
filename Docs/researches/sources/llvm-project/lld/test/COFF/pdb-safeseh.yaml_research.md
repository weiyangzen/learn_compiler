# Research: sources/llvm-project/lld/test/COFF/pdb-safeseh.yaml

## Purpose
Tests relocation of CodeView `S_GDATA32` records that refer to the linker-provided SafeSEH handler table symbol.

## Important APIs/Data Structures
`yaml2obj`, `lld-link -safeseh:no -debug`, `llvm-pdbutil dump -globals`, CodeView `S_GDATA32`, `.secrel32`, `.secidx`, and `___safe_se_handler_table`.

## Control Flow
The YAML object contains debug records with section-relative and section-index relocations against an absolute linker-generated symbol. After linking, the PDB global stream is dumped to confirm the global data symbol resolves to the expected section and offset.

## Dependencies
Uses COFF YAML relocations, absolute synthetic symbols, CodeView relocation application, and PDB global symbol emission.

## Integration Points
Mirrors MSVC CRT load-config debug info and ensures LLD's PDB relocation logic matches MSVC behavior for SafeSEH-related symbols.

## Risks
Incorrect absolute-symbol relocation can produce unusable global debug records or reject valid CRT-style objects.

## Test/Build Signals
The globals dump must contain `___safe_se_handler_table` as an `S_GDATA32` record with address `0003:0000`.
