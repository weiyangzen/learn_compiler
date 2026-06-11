# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolLabel.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolLabel.h`
Typed wrapper for label symbols. It forwards address/location/name plus selected function-like flags such as custom calling convention and no-return/no-inline markers. Dependencies are only the common symbol layer. Integration-wise it represents local code labels in function scopes. Risk/study note: labels sharing some function flags hints at raw-record reuse in the underlying PDB format.
