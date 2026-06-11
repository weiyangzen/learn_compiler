# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-worker-ast.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-worker-ast.cpp`
AST-dump test for `worker` clause nodes in orphaned, `parallel`, `serial`, and `kernels` contexts. It covers bare `worker`, `worker(CTI)`, `worker(num:IsI)`, and `worker(num:I)` with template parameters and user-defined conversions, then verifies the instantiated AST contains either `DeclRefExpr`, `ImplicitCastExpr`, or `SubstNonTypeTemplateParmExpr` as appropriate. This file mainly guards AST representation and parent association for `worker`, complementing the stricter legality rules in the clause-diagnostics file.
