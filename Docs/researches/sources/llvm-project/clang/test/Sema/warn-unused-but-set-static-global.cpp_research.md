# Research: sources/llvm-project/clang/test/Sema/warn-unused-but-set-static-global.cpp

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-unused-but-set-static-global.cpp`
C++17 version of the previous test, adding `thread_local`, named and anonymous namespaces, internal-linkage static data members, and attribute suppression via `[[maybe_unused]]` / `__attribute__((unused))`. It distinguishes internal-linkage members that should warn from external-linkage class statics that should not. Integration role is linkage-sensitive unused-write analysis in C++.
