# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/Hash.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/Native/Hash.h`
Purpose: declares native PDB hash functions. Important symbols: `hashStringV1`, `hashStringV2`, and `hashBufferV8`. Dependencies/integration: used by named-stream maps, symbol hash streams, and other PDB structures that key by hash. Risks/study notes: these functions are protocol-level; changing behavior would break file compatibility.
