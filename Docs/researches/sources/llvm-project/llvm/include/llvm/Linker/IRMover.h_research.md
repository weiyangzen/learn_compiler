# Research: sources/llvm-project/llvm/include/llvm/Linker/IRMover.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/Linker/IRMover.h`
Purpose: low-level IR linker/mover that merges globals, metadata, and identified struct types from source modules into a composite module. Important symbols: `IRMover`, `IdentifiedStructTypeSet`, `StructTypeKeyInfo`, `LazyCallback`, and `NamedMDNodesT`. Dependencies: `Module`, `GlobalValue`, metadata types, dense containers, `unique_function`, and `Error`. Integration role: core engine used by higher-level linkers/importers, including ThinLTO import paths via `IsPerformingImport`. Risks/study notes: identified struct uniquing is subtle, especially opaque-to-nonopaque transitions; lazy linking callback controls transitive additions and can affect correctness or size if mishandled.
