# Research: sources/llvm-project/clang/test/SemaCXX/cxx20-check-fptr-constraints.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx20-check-fptr-constraints.cpp`
Purpose: verifies that references to constrained functions fail when constraints are unsatisfied, even for function pointer formation and `decltype`. Key symbols are `S<T>::f(int) requires false` and uses through direct call, address-of, and `decltype(S<int>::f)`. Integration role is constrained lookup/Sema enforcement from P1972-style function references.
