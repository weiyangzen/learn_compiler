# Research: sources/llvm-project/clang/test/SemaCXX/null-cast.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/null-cast.cpp`
Single-case UB warning test: binding a dereferenced null pointer to a reference through `static_cast<A&>(*(B*)0)` must warn. `B` virtually derives from `A` to force nontrivial reference binding. Integration is null-dereference diagnostics in cast expressions.
