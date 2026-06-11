# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeCustom.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeCustom.h`
Wrapper for custom/OEM-defined type symbols. It exposes OEM id and OEM symbol id only. Dependencies are the common symbol infrastructure. Integration-wise this is the typed escape hatch for nonstandard type records. Risk/study note: meaningful interpretation requires out-of-band vendor knowledge.
