# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-self-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-self-clause.c`
Purpose: semantic testing for compute `self` in C, both as a bool-like expression and in interaction with `if`. `BoolExpr` enforces scalar-condition parsing; `WarnMaybeNotUsed` checks the warning that `self` has no effect when an `if` clause is true, plus non-warning/error cases when one side fails to build. Integration role: captures a clause-specific warning not covered by generic condition semantics. Risk: warning timing depends on whether erroneous clauses are entered into the AST.
