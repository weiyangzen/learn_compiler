# Research: sources/llvm-project/clang/test/Analysis/symbol-reaper-lambda.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/symbol-reaper-lambda.cpp`
Purpose: verifies the symbol reaper keeps reference-captured locals alive through lambda modeling. The key detail is the comment that `LambdaExpr` is modeled as a `lazyCompoundVal` of a temporary region containing captures, including the reference to `ref_captured`. Integration role: tests liveness across synthesized closure objects and delayed `operator()` access. Risk: pruning captured regions too early would turn a live reference into garbage and yield spurious diagnostics.
