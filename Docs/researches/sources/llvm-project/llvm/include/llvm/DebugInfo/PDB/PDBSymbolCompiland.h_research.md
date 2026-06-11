# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolCompiland.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolCompiland.h`
Typed wrapper for compiland/module symbols. Exposes edit-and-continue state, lexical parent, library name, module name, plus explicit helpers for source file name/full path. Dependencies are `PDBSymbol`, `PDBTypes`, and `raw_ostream` declarations. Integration-wise this is the module-level node that session source-file and line-number queries refer back to. Risk/study note: source-file helpers are higher-level conveniences whose exact fallback behavior is not visible here.
