# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/non-const-parameter.c

## Purpose
C-language smoke test for `readability-non-const-parameter`, including old-style parameter syntax coverage.

## Important APIs/Data Structures
Uses a C function taking an `int *` parameter that is only read. The check recommends `const int *`.

## Control Flow
The run executes under C99, C11, and C17 modes. The single function body demonstrates that the pointer target is not modified, so the diagnostic and fix should apply.

## Dependencies
Depends on C language parsing across three standards and clang-tidy's dataflow-like parameter mutation analysis.

## Integration Points
Complements the larger C++ test with pure C mode coverage for const-qualification fixes.

## Risks
C syntax and old-style declarations can make insertion points different from C++. A wrong fix could place `const` in an invalid location.

## Test/Build Signals
Passing requires one warning and one fix line for each configured C standard run.
