# Research: sources/llvm-project/clang/test/Analysis/DeleteWithNonVirtualDtor.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/DeleteWithNonVirtualDtor.cpp`
Purpose: analyzer test for `alpha.cplusplus.DeleteWithNonVirtualDtor`, tracking polymorphic objects deleted through non-virtual base pointers across assignments, casts, arrays, and helper calls.  
Key symbols/deps: `Virtual`/`NonVirtual` hierarchies, `create`, `sink`, reinterpret/C-style casts, expected notes and warnings; integration role is path-sensitive provenance tracking from allocation/cast to delete site.
