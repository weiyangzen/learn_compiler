# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-dependence.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-dependence.cpp`
Exercises substitution into constructs that are instantiation-dependent but not fully dependent, especially `void_t`, qualifiers, base classes, and dependent member expressions. Important areas are `PR24076` (`decltype(declval<T>() + 1)`), `PR46791` partial specializations with `void_t`, `TypeQualifier`, `BaseClass1`, and `MemberOfInstantiationDependentBase`; dependency is `-std=c++23`. Integration role is deep Sema coverage for “substitute now vs defer” decisions; risk is high because many cases distinguish parser dependence, semantic dependence, and overload/partial ordering.
