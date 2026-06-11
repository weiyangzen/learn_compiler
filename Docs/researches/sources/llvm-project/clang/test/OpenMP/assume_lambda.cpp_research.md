# Research: sources/llvm-project/clang/test/OpenMP/assume_lambda.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/assume_lambda.cpp`
Purpose: parser/AST-print regression showing OpenMP `assume` regions do not break lambda parsing/printing in C++11. Important symbols are `foo(int)`, `C::foo(int)`, and lambdas assigned to `fn` inside `#pragma omp assume ...` blocks; comments note assumptions are currently discarded after parsing. Dependencies are OpenMP 6.0 assume parsing and AST printing. Risk/study note: this is purely syntactic today; there is no semantic propagation being checked.
