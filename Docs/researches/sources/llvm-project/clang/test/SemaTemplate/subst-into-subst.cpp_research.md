# Research: sources/llvm-project/clang/test/SemaTemplate/subst-into-subst.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/subst-into-subst.cpp`
Concepts regression for substituting dependent template arguments into already-substituted atomic constraints. `A/B/C/D/E` use `X<1,T>` and equivalent-looking expressions to test atomic-constraint identity/equivalence, affecting ambiguity between constrained overloads `f` and `g`. Integration role is subtle but important for constraint normalization and overload resolution correctness.
