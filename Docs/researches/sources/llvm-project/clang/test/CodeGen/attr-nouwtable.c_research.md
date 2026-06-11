# Research: sources/llvm-project/clang/test/CodeGen/attr-nouwtable.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-nouwtable.c`
Purpose: ensures `__attribute__((nouwtable))` suppresses `uwtable` even when the TU is compiled with `-funwind-tables=2`. The only symbol is `test1`. Integration is attribute override against a global codegen policy; low complexity, but this is unwind-info ABI-adjacent.
