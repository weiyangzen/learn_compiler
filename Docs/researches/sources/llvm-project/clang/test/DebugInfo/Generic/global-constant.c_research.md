# Research: sources/llvm-project/clang/test/DebugInfo/Generic/global-constant.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/global-constant.c`
Purpose: ensures a referenced internal global constant with address taken is emitted exactly once in debug info with a stack-value constant expression. Important symbols are `static const int i = 1`, `g(&i, i)`, and the single `globals:` entry. Integration is dedup between addressable constant global and constant-value expression emission; risk is duplicate globals or lost constant expression.
