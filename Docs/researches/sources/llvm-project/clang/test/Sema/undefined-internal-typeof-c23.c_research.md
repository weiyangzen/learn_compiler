# Research: sources/llvm-project/clang/test/Sema/undefined-internal-typeof-c23.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/undefined-internal-typeof-c23.c`
- Purpose: confirms `typeof(&f)` in C23 does not count as a problematic use of an undefined internal function.
- Important symbols/configuration: only `static int f(void);` and `typeof(&f) x;`.
- Dependencies/integration: `-std=c23 -pedantic-errors`, expected no diagnostics.
- Risks/study notes: complements the previous file with a narrow positive case.
