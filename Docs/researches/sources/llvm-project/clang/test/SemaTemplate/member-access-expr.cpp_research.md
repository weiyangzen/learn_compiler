# Research: sources/llvm-project/clang/test/SemaTemplate/member-access-expr.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/member-access-expr.cpp`
Broad suite for member access expressions through qualified bases, typedef-named bases, conversion operators, pseudo-destructors, overload selection, and static-member misuse. Key areas include `x.Base::f0()`, `x.CrazyBase::f0()`, `value.operator T()`, `ptr->T::~T()`, `X5<T>::f/g`, and several PR regressions. Integration role is core template semantic coverage for member-access parsing plus post-instantiation checking; risk is mixed mode behavior (C++98 vs C++11) and note locations.
