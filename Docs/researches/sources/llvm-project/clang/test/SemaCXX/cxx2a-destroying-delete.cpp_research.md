# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-destroying-delete.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-destroying-delete.cpp`
Purpose: validates C++20 destroying delete declaration rules, lookup, overload selection, accessibility, inheritance conversions, and delete-from-new behavior. Important symbols are `std::destroying_delete_t`, many `operator delete` signatures, and namespaces for conversion/selection/access regressions. Integration role is Sema coverage for a very specific ABI-affecting feature; study the required first-parameter type and optional extra parameters, since many diagnostics hinge on that exact signature shape.
