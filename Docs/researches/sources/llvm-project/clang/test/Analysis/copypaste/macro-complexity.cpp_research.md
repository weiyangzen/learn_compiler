# Research: sources/llvm-project/clang/test/Analysis/copypaste/macro-complexity.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/macro-complexity.cpp`
Tests how macro expansions contribute to clone-complexity thresholds. The file shows manual code exceeds `MinimumCloneComplexity`, equivalent macro-generated code should not, and deeply nested macros still contribute nonzero complexity. Integration role is complexity accounting, not equivalence alone.
