# Research: sources/llvm-project/clang/test/AST/attr-sized-by-or-null-struct-ptrs.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-sized-by-or-null-struct-ptrs.c`
General AST coverage for `__sized_by_or_null` attachment and field-reference resolution. Important cases are anonymous structs, type-position spelling, nested pointers, and function pointers; like the `counted_by_or_null` test, comments intentionally preserve known AST/sema bugs as current behavior.
