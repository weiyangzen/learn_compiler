# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymDumper.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymDumper.h`
Abstract visitor-style dumper for user-facing `PDBSymbol` subclasses. It declares per-concrete-type `dump` methods plus `dumpRight` hooks for type spellings, and stores `RequireImpl` to control fallback behavior. Dependencies are `PDBTypes`, raw ostream forward declarations, and the symbol class family. Integration-wise each `PDBSymbol` delegates pretty-printing through this interface. Risk/study note: adding new symbol classes requires updating this surface to avoid silent generic dumps.
