# Research: sources/llvm-project/clang/test/SemaTemplate/trailing-return-short-circuit.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/trailing-return-short-circuit.cpp`
Purpose: verifies constrained-template short-circuiting in `requires` clauses, including equivalent behavior on a normal declaration and a trailing-return-style declaration. Symbols are `Foo`, `TrailingReturn`, `HasValue`, and `HasValueLarge`; expected notes pin which sub-constraint failed. Study note: the core risk is eagerly instantiating `T::value` when `sizeof(T) > 2` should already satisfy the disjunction.
