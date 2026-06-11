# Research: sources/llvm-project/clang/test/AST/attr-counted-by-or-null-struct-ptrs.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-counted-by-or-null-struct-ptrs.c`
General AST-dump coverage for `__counted_by_or_null` on struct pointers, with and without experimental late parsing. It exercises complete types, anonymous structs, type-position spelling, nested pointers, and function-pointer oddities, while comments call out current misparsing as declaration attributes and sema gaps; integration role is to pin down current AST behavior, even when behavior is known wrong.
