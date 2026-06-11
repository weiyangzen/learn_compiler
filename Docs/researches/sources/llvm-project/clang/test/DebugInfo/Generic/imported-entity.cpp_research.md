# Research: sources/llvm-project/clang/test/DebugInfo/Generic/imported-entity.cpp

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/imported-entity.cpp`
Purpose: checks `using` declarations produce `DIImportedEntity` entries in the compile unit. Important symbols are `namespace std { class A; }`, `using std::A`, and the CU `imports:` list. Integration is C++ imported-declaration debug metadata; risk is duplicate or missing import entries.
