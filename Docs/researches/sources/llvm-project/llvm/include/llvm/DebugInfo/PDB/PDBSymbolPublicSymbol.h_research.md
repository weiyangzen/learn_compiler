# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolPublicSymbol.h

Source group: `group-006188-f96ba95e0760`
Grouped report: `Docs/researches/groups/group-006188-f96ba95e0760_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/PDB/PDBSymbolPublicSymbol.h`
Typed wrapper for public/exported symbol records. Important forwarded properties are address, code/function classification, length, lexical parent, managed/MSIL flags, name, RVA/VA, and undecorated name. Dependencies are standard symbol wrappers. Integration-wise this is the user-facing view over public-symbol stream lookups. Risk/study note: public symbols are often less richly typed than full function/data symbols.
