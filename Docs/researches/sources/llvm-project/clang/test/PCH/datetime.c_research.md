# Research: sources/llvm-project/clang/test/PCH/datetime.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/datetime.c`
Purpose: checks that building a PCH using `__DATE__` or `__TIME__` emits the expected warning. Important symbol is `const char *p = __DATE__;`. Dependencies/integration: PCH reproducibility metadata and builtin macro detection. Risk/study note: warning exists because such PCHs are inherently non-reproducible/time-sensitive.
