# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolFunc.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolFunc.h`
Typed wrapper for function-instance symbols. Important surface includes address/range info, calling-convention-related flags, class/lexical parent, frame/register properties, inline/noreturn/security/debug flags, undecorated name, virtual-ness, signature symbol access, plus helpers `isDestructor()`, `getArguments()`, `getLineNumbers()`, and `getCompilandId()`. Dependencies include `PDBSymbolTypeFunctionSig`, `PDBSymbolData`, and child enumeration. Integration-wise this is the central callable/code symbol abstraction. Risk/study note: the large flag surface means consumers should not assume all booleans are meaningful for every language/backend.
