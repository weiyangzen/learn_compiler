# Research: sources/llvm-project/clang/test/Analysis/silence-checkers-and-packages-core-all.cpp

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/silence-checkers-and-packages-core-all.cpp`
Purpose: validates `silence-checkers` when targeting a whole package (`core`) or selected checkers, and verifies bad names hard-fail. Important symbols are the divide-by-zero and null-deref probes plus `CHECK-CHECKER-ERROR`/`CHECK-PACKAGE-ERROR`. Integration role is analyzer configuration parsing and warning suppression routing; study note: compiler warnings still appear, analyzer reports should not.
