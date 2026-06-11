# Research: sources/llvm-project/clang/include/clang/Index/DeclOccurrence.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Index/DeclOccurrence.h`
- Purpose: compact representation of one symbol occurrence in a file for indexing.
- Important symbols: `DeclOccurrence` stores `SymbolRoleSet`, file `Offset`, a `PointerUnion` of `Decl*` or `MacroInfo*`, optional `MacroName`, and related-symbol edges; ordering is by offset.
- Integration/risk/study notes: this bridges semantic entities to source-order index records. The macro-vs-decl union is important for consumers that treat macro indexing as first-class rather than bolted on later.
