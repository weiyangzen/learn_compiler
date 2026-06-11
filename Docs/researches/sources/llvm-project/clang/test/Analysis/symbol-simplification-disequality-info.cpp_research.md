# Research: sources/llvm-project/clang/test/Analysis/symbol-simplification-disequality-info.cpp

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-disequality-info.cpp`
Purpose: FileCheck-based inspection of how solver disequality metadata is simplified as constraints eliminate `b` then `c` from `a + b + c != d`. `clang_analyzer_printState()` snapshots are checked for `"disequality_info"` structure before and after simplification. Integration role: validates not only symbolic equivalence classes but also the side-table of disequalities. Risk is stale or unsimplified disequality records after canonicalization, which can poison later reasoning.
