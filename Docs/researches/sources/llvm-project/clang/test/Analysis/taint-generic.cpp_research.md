# Research: sources/llvm-project/clang/test/Analysis/taint-generic.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-generic.cpp`
Purpose: C++ companion to taint-generic C coverage, focused on namespace/member-function matching in YAML-configured sources, filters, and sinks. It also checks taint behavior for templated sources returning aggregates, and correct handling of `__format__` attributes on free functions, instance methods, and static methods. Integration role: validates that taint configuration matching respects C++ scopes and method signatures instead of just unqualified names. Risks include scope overmatching, underpropagation into aggregates, and misinterpreting format-attribute argument indices for methods.
