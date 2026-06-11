# Research: sources/llvm-project/clang/test/CodeGenCXX/stmtexpr.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/stmtexpr.cpp`
Deep regression suite for GNU statement-expressions in C++: temporary construction/destruction, array-to-pointer decay, gotos out of cleanup scopes, scalar/lvalue/complex spill behavior for dominance, and volatile-load preservation. Key fixtures are `A`, `B`, several `foo*` functions, and `cleanup_exit_*` cases with explicit `FileCheck` control-flow expectations. High-risk area is cleanup generation when branches exit a full-expression, because the test explicitly checks spill/reload strategy to preserve SSA dominance.
