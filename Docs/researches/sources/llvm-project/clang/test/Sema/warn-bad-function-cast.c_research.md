# Research: sources/llvm-project/clang/test/Sema/warn-bad-function-cast.c

Source group: `group-006058-08d13b801705`
Grouped report: `Docs/researches/groups/group-006058-08d13b801705_research.md`

## `sources/llvm-project/clang/test/Sema/warn-bad-function-cast.c`
- Purpose: tests `-Wbad-function-cast` for casts of function-call results to unrelated non-void types.
- Important symbols: functions returning scalar, pointer, enum, complex, `_Bool`, and fixed-point `_Fract`; `foo` enumerates allowed and disallowed cast patterns.
- Dependencies/integration: built with `-ffixed-point` to include fixed-point coverage; the warning is about cast mismatch after a call, not general cast legality.
- Risks/study notes: watch the distinction between “similar” casts the test accepts (widening/narrowly related) and truly non-matching domain changes like pointer-to-integer or complex-to-real.
