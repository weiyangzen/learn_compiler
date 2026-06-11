# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolExe.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolExe.h`
Typed wrapper for the PDB’s executable/global-scope symbol. Important fields are age, GUID, private-symbol/CTypes flags, machine type, name, signature, symbols file name, and pointer byte size; there is also a private `dumpChildren` helper. Dependencies are standard symbol wrappers and `raw_ostream`. Integration-wise this is the root scope returned by `IPDBSession::getGlobalScope()`. Risk/study note: pointer size is derived behavior, not a raw field.
