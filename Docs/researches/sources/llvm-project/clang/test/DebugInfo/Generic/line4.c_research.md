# Research: sources/llvm-project/clang/test/DebugInfo/Generic/line4.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/line4.c`
Purpose: checks `-gcolumn-info` actually preserves column distinctions, here on `return c;`. Key symbol is `foo` with a compressed declaration/return layout. Integration is column tracking into `DILocation`; risk is column elision.
