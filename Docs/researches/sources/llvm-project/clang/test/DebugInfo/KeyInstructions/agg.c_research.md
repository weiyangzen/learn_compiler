# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/agg.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/agg.c`
Purpose: validates key-instruction `atomGroup/atomRank` annotations for aggregate copies, vector element assignment, matrix element assignment, and return. Important symbols are `Struct`, vector `c`, matrix `m`, and function `fun`. Integration is key-instruction grouping over multi-instruction source actions; risk is exact grouping policy churn.
