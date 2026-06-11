# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBSymbolData.cpp

Source group: `group-006329-ce646631d2e1`
Grouped report: `Docs/researches/groups/group-006329-ce646631d2e1_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/PDBSymbolData.cpp`
Purpose: data/variable-symbol helpers for line-number lookup and compiland ownership recovery. Key logic is `getLineNumbers()` (prefer RVA, else section+offset) and `getCompilandId()` (prefer first line record, else scan section contributions, else walk lexical parents). Integration: used to map variables back to source and compile units. Risks/study: section-contrib lookup is linear, unresolved cases return `0`, and parent walking depends on consistent raw-symbol parent IDs.
