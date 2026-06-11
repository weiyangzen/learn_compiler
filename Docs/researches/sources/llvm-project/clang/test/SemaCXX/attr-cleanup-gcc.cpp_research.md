# Research: sources/llvm-project/clang/test/SemaCXX/attr-cleanup-gcc.cpp

Source group: `group-006062-193b181b3432`
Grouped report: `Docs/researches/groups/group-006062-193b181b3432_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-cleanup-gcc.cpp`
Purpose: GCC-compat warning test for `cleanup` attribute arguments that are not simple identifiers. `N::c1` and `c3<int>` are accepted by Clang but warned as GCC-incompatible, while plain `c2` is fine. Integration role is compatibility diagnostics, not core semantics.
