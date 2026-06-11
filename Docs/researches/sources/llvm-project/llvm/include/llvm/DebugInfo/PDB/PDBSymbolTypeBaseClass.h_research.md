# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeBaseClass.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeBaseClass.h`
Wrapper for base-class relationship symbols. Important fields include access, owning class parent, referenced base type, UDT kind, offsets, virtual-base metadata, qualifier flags, and assorted UDT feature flags. Dependencies include `IPDBRawSymbol` and standard symbol infra. Integration-wise it is a relationship node used by UDT layout and class browsing. Risk/study note: virtual-base handling spans multiple ids/offsets and is a common source of confusion.
