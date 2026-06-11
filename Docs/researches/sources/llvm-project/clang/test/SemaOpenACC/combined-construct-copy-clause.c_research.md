# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copy-clause.c

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copy-clause.c`
Purpose: C semantic test for `copy` clause validity, deprecated aliases, valid variable/subarray/composite-member operands, invalid expressions/casts, subarray range checking, and modifier legality. It also verifies `copy` is invalid on plain `loop`. Integration role: baseline data-clause validator for C. Risk/study note: modifier handling is important here; `always`, `alwaysin`, `alwaysout`, and `capture` are accepted, while `readonly`/`zero` are not.
