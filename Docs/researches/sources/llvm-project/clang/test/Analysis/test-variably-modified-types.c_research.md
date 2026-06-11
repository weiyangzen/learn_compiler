# Research: sources/llvm-project/clang/test/Analysis/test-variably-modified-types.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/test-variably-modified-types.c`
Purpose: regression for call-graph construction through variably modified types. `testVariablyModifiedTypes` declares `int mytype[getArraySize(x)];`, and the analyzer must still visit `getArraySize` and report the null dereference there. Integration role: ensures VLA type evaluation participates in analysis traversal. Risk is silently skipping bugs embedded in size expressions.
