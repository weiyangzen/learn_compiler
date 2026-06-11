# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-subst-2.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-depth-subst-2.cpp`
Small test for recursion-depth failure during substitution in an overloaded operator template. `operator+` forms `S<T() + T()>`, and `s + s` with `S<0>` under `-ftemplate-depth=2` forces recursive substitution. Risk is primarily diagnostic text/count stability.
