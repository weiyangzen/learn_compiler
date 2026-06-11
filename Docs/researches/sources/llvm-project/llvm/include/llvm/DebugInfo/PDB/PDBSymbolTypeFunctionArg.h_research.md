# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeFunctionArg.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolTypeFunctionArg.h`
Wrapper for function-argument type nodes. It exposes class parent, lexical parent, and argument type id. Dependencies are minimal. Integration-wise this is what `PDBSymbolTypeFunctionSig::getArguments()` likely returns. Risk/study note: there is no name here, only type linkage.
