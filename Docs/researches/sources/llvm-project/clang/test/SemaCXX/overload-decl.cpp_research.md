# Research: sources/llvm-project/clang/test/SemaCXX/overload-decl.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/overload-decl.cpp`
Declaration-side overload checks: duplicate signatures differing only by return type, static vs non-static member conflicts, cv/ref qualifiers in members, and multiple `main` definitions. `GH93456` adds modern static/non-static conflict coverage. Integration is redeclaration / overload-set formation.
