# Research: sources/llvm-project/llvm/include/llvm/Linker/Linker.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/Linker/Linker.h`
Purpose: public module-linking wrapper over `IRMover`. Important symbols: `Linker`, `Flags` (`OverrideFromSrc`, `LinkOnlyNeeded`), instance `linkInModule`, and convenience static `linkModules`. Dependencies: `StringSet`, `IRMover`, `Module`, optional internalization callback. Integration role: user-facing API for merging one module into another while optionally collecting names to internalize after link. Risks/study notes: error model is legacy boolean-return-on-error; `Flags` materially change symbol resolution semantics, so callers need to understand override vs selective linking behavior.
