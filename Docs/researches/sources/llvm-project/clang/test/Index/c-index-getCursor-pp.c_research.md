# Research: sources/llvm-project/clang/test/Index/c-index-getCursor-pp.c

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/c-index-getCursor-pp.c`
Cursor-at-preprocessor regression covering macro definitions/expansions, inclusion directives, `__FILE__`, `#ifdef`, `defined()`, and cursors inside macro definitions. It verifies cursor lookup works on preprocessing tokens both normally and in editing mode.
