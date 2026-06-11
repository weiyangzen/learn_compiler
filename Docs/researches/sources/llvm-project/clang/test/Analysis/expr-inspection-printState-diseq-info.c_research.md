# Research: sources/llvm-project/clang/test/Analysis/expr-inspection-printState-diseq-info.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/expr-inspection-printState-diseq-info.c`
- Purpose: `clang_analyzer_printState` JSON regression for disequality classes.
- Important symbols: `test_disequality_info`, symbolic expressions `e1`, `e2`, `b1 != c0`.
- Integration/risk notes: checks emitted `disequality_info` normalization and class membership after arithmetic simplification.
