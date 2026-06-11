# Research: sources/llvm-project/clang/test/Analysis/expr-inspection-printState-eq-classes.c

Source group: `group-005040-d1077d9820b9`
Grouped report: `Docs/researches/groups/group-005040-d1077d9820b9_research.md`

## `sources/llvm-project/clang/test/Analysis/expr-inspection-printState-eq-classes.c`
- Purpose: print-state regression for equivalence classes.
- Important symbols: `test_equivalence_classes`, conditions `a + b != c`, `a != d`, `b != 0`.
- Integration/risk notes: expects one disequality class and one equivalence class, showing that arithmetic constraints update symbolic equalities.
