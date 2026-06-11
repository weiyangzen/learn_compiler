# Research: sources/llvm-project/llvm/include/llvm/MC/MCSymbolELF.h

Source group: `group-006222-952b5df162f2`
Grouped report: `Docs/researches/groups/group-006222-952b5df162f2_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCSymbolELF.h`
ELF symbol subclass adds optional `SymbolSize` and format-specific setters/getters for visibility, `other`, type, binding, weakref/signature, and memtag state. The important point is that ELF-specific symbol table fields are exposed here rather than on `MCSymbol`; callers must treat unset size/binding as meaningful state.
