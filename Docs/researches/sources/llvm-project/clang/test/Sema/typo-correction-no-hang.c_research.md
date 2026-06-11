# Research: sources/llvm-project/clang/test/Sema/typo-correction-no-hang.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/typo-correction-no-hang.c`
- Purpose: regression against hangs in typo correction on chained member expressions in C.
- Important symbols/configuration: two functions using undeclared `g_910` with valid/invalid member names.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: crash/hang prevention is the main role; diagnostics themselves are simple undeclared-identifier errors.
