# Research: sources/llvm-project/clang/test/CodeCompletion/ordinary-name.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/ordinary-name.c`
C ordinary-name completion test with system-header filtering and debugger-support mode. Reserved/system identifiers like `__INTEGER_TYPE` are normally suppressed but reappear with `-fdebugger-support`, while visible locals/types/macros remain suggested.
