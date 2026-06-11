# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-default-3.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-default-3.cpp`
Minimal positive test showing that a default template argument `U = A<T*>` is instantiated and used as a base class. Symbols are `A<T*>`, `B<T> : U`, and specialized `A<int*>` / `A<float*>`; dependency is only successful semantic instantiation. Study note: this is a sanity/regression anchor for default-argument base substitution without diagnostics.
