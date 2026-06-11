# Research: sources/llvm-project/clang/test/Sema/builtin-masked.cpp

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-masked.cpp`
Purpose: C++ template-instantiation companion for masked builtins. Template helpers `load` and `store` intentionally pass vector pointers where scalar pointers are required, and `test_masked` drives instantiation notes. Integration role: ensures diagnostics survive template substitution cleanly.
