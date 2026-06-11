# Research: sources/llvm-project/clang/test/SemaCXX/warn-overloaded-virtual.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-overloaded-virtual.cpp`
Purpose: validates `-Woverloaded-virtual` for derived declarations that hide base virtual overload sets. It covers single/multiple inheritance, `using` recovery, static vs virtual names, virtual inheritance, anonymous namespaces, and explanatory notes describing signature mismatches; study note is that it also documents a non-virtual hiding FIXME outside the main warning scope.
