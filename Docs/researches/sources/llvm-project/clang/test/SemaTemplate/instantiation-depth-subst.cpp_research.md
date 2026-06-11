# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-subst.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-subst.cpp`
Analogous depth test for trailing-return-type substitution recursion. `auto f(T t) -> decltype(f(t))` under C++11 recurses when called with `S{}`; dependency is template-depth limit `2`. Integration role is ensuring depth checks also trigger in `decltype`-based return deduction paths.
