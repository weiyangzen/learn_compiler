# Research: sources/llvm-project/clang/test/SemaTemplate/alias-template-nondependent.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/alias-template-nondependent.cpp`
Regression for nondependent alias/template substitutions inside function return types. `non_dependent_typedef` and `non_dependent_alias` should both resolve to the same function pointer type, while `non_dependent_via_sizeof` intentionally fails when `sizeof(T)` becomes invalid for `void`. Integration role is determining when alias uses are truly nondependent; study note: the `using a = ...` redeclarations encode the expected canonical equivalence.
