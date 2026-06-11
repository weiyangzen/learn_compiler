# Research: sources/llvm-project/clang/test/SemaTemplate/recovery-tree-transform.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/recovery-tree-transform.cpp`
Tiny recovery-AST test for variable template instantiation through a malformed dependent expression. `p<T> = &void(T::error)` should emit both rvalue-address and invalid `int::error`-style diagnostics, with `q = p<int>` forcing instantiation. Integration role is tree-transform error recovery for variable templates.
