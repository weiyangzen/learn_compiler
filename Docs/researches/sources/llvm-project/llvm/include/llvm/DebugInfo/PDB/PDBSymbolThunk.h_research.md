# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolThunk.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolThunk.h`
Typed wrapper for thunk symbols. It exposes addressing, class/lexical parent, type, target address triplet (section/offset/RVA/VA), thunk ordinal, virtual-base offset, and qualifier/virtual flags. Dependencies are the common symbol framework. Integration-wise it models compiler/linker-generated call indirections. Risk/study note: target-vs-source address interpretation is easy to confuse here.
