# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDB.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDB.h`
Minimal entry points for opening a PDB or an EXE and producing an `IPDBSession`. Important configuration is `PDB_ReaderType`, which selects between DIA and native backends. Dependencies are `IPDBSession`, `PDBTypes`, and LLVM `Error`; integration-wise this is the public API boundary for consumers that do not want backend-specific construction. Risk/study note: the comment says only DIA was supported when written, so backend availability/version skew should be checked in implementations.
