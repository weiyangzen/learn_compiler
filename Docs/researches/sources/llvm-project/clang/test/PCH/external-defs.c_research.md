# Research: sources/llvm-project/clang/test/PCH/external-defs.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/external-defs.c`
Purpose: non-chained version of the external-definitions emission test. Important symbols are `x2`, `incomplete_array2`, `incomplete_array3`, and later `struct S` definition, with shell `grep` checks on emitted globals. Dependencies/integration: PCH CodeGen of tentative definitions and incomplete arrays. Risk/study note: absence of `z` remains the negative check.
