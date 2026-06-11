# Research: sources/llvm-project/clang/test/DebugInfo/Generic/file-change.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/file-change.c`
Purpose: checks file changes from `#line` directives are represented with `DILexicalBlockFile`, not lexical blocks. Important symbols are synthetic files `m.c` and `m.h` inside `foo`. Integration is file/line remapping in debug scopes; risk is scope-node overproduction or wrong file nesting.
