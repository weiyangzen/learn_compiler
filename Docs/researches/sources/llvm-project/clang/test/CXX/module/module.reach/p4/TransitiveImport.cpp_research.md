# Research: sources/llvm-project/clang/test/CXX/module/module.reach/p4/TransitiveImport.cpp

Source group: `group-005097-a82a4b4e9050`
Grouped report: `Docs/researches/groups/group-005097-a82a4b4e9050_research.md`

## `sources/llvm-project/clang/test/CXX/module/module.reach/p4/TransitiveImport.cpp`
Purpose: positive test that a type from a transitively imported interface can still be reachable enough for use through an exported function result, even if its names are not found by lookup. `bar()` returns `foo{}` from the imported module. Study note: this captures the note in the standard about reachability vs lookup.
