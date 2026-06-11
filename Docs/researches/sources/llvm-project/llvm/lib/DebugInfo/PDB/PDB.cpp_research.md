# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/PDB.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/PDB.cpp`
- Small factory layer selecting native vs DIA session loading for PDBs and EXEs.
- For native mode, `loadDataForPDB()` delegates to `NativeSession::createFromPdbPath()` and `loadDataForEXE()` first resolves the matching PDB path via `NativeSession::searchForPdb()`.
- Integration is public API surface; behavior is compile-time gated by `LLVM_ENABLE_DIA_SDK`.
