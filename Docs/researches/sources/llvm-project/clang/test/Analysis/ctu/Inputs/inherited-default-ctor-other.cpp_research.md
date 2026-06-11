# Research: sources/llvm-project/clang/test/Analysis/ctu/Inputs/inherited-default-ctor-other.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/inherited-default-ctor-other.cpp`
Support TU for a CTU crash regression involving inherited constructors in recursive templates. `llvm::impl`, `llvm::container`, and `clang::DeclContextLookupResult::SingleElementDummyList` are present so the importer touches a pattern that previously crashed when analyzing headers.
