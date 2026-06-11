# Research: sources/llvm-project/clang/test/Analysis/ctu/inherited-default-ctor.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/inherited-default-ctor.cpp`
Driver test for the inherited-constructor crash case using `-analyzer-opt-analyze-headers`. It imports `DeclContextLookupResult::SingleElementDummyList` from the support TU and asserts header analysis plus CTU load do not crash.
