# Research: sources/llvm-project/clang/test/Modules/placement-new-reachable.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/placement-new-reachable.cpp`
Purpose: tests reachability/visibility of placement `operator new` across module boundaries. Key symbols are `placement.h`’s global placement new, exported `A<T>` and `B` constructors using placement new, and `Use.cpp` distinguishing direct `::operator new(...)` from `new (ptr) int(43)`. Integration role is name reachability analysis for module exports; risk is over-exporting helper declarations used only in non-inline definitions or under-exporting declarations needed by clients.
