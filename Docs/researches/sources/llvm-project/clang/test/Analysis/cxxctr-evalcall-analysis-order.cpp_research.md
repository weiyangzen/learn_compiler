# Research: sources/llvm-project/clang/test/Analysis/cxxctr-evalcall-analysis-order.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxxctr-evalcall-analysis-order.cpp`
`EvalCall` contract test for constructors. Constructors should get `EvalCall` with the correct argument count, while `operator new` and `operator delete` intentionally must not receive `EvalCall` because their default modeling/inlining rules differ.
