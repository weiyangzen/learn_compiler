# Research: sources/llvm-project/clang/test/Analysis/ctu/Inputs/cxxdefaultinitexpr-import.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/cxxdefaultinitexpr-import.cpp`
Imported C++ TU for CTU default-initializer regression. It defines `QMultiHash`, `QDomElementPrivate`, `importee()`, and `foo::value`, combining default member initializers, heap allocation in a delegating constructor, and template statics. Study note: the point is import stability, not diagnostics.
