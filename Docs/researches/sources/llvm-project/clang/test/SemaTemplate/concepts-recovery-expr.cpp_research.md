# Research: sources/llvm-project/clang/test/SemaTemplate/concepts-recovery-expr.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/concepts-recovery-expr.cpp`
Diagnostics-quality test for concepts whose constraint expression references a previously diagnosed invalid expression (`CausesRecoveryExpr`). It compares plain `requires CausesRecoveryExpr`, named concept `ReferencesCRE<T>`, and abbreviated syntax across free, member, and static member templates, ensuring “constraint depends on a previously diagnosed expression” is surfaced consistently while still considering other candidates. Integration role is recovery-expression propagation into constraint satisfaction.
