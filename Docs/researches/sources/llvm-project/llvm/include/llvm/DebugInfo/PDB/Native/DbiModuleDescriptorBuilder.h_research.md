# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiModuleDescriptorBuilder.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/DbiModuleDescriptorBuilder.h`
Purpose: builds one DBI module descriptor plus its associated symbol/debug streams for PDB writing. Important symbols: `SymbolListWrapper`, `StringTableFixup`, merge-symbol callback machinery, subsection accumulation APIs, stream-index access, serialized-length calculation, `finalize`, `finalizeMsfLayout`, and commit methods for descriptor and symbol stream. Dependencies/integration: owned by `DbiStreamBuilder`, allocates streams in `MSFBuilder`, and can merge already-serialized or rewrite-needed symbol sources. Risks/study notes: symbol rewriting is callback-driven and fixup-sensitive; this builder mixes metadata layout with delayed symbol-stream materialization, so offset accounting must stay exact.
