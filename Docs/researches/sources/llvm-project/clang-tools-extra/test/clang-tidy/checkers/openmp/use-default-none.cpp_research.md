# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/openmp/use-default-none.cpp

## Purpose
This file tests `openmp-use-default-none`, which encourages OpenMP directives that support `default` clauses to use `default(none)`.

## Important APIs/Data Structures
The file consists of OpenMP pragmas in small functions. It covers `for`, `parallel`, `task`, `teams` inside `target`, `taskloop`, and combined `parallel for` directives with absent, `default(none)`, `default(shared)`, and `default(firstprivate)` clauses.

## Control Flow
Runtime control flow is incidental loop bodies. The logical test flow starts with a null case for `omp for`, then positive and negative cases for single directives, then a representative combined directive. For each directive that supports `default`, missing or non-`none` clauses should warn; existing `default(none)` should not.

## Dependencies
Two RUN lines execute `%check_clang_tidy`: one as C++ and one as C11 with `-x c`. Both use `-fopenmp=libomp` and `-fopenmp-version=51`.

## Integration Points
The file integrates with OpenMP clause inspection, directive kind naming, note emission for existing clauses, and dual C/C++ parsing.

## Risks
The checker must avoid diagnostics on directives that cannot legally carry `default`, such as plain `for`, while still handling combined directives by naming the combined directive accurately.

## Test/Build Signals
`CHECK-NOTES` expect warnings for missing or non-`none` default clauses and notes pointing to existing `default(shared)` or `default(firstprivate)` clauses. No diagnostics should occur for `default(none)` or the null `omp for` case.
