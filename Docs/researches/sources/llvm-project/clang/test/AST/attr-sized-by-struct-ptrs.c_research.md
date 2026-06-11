# Research: sources/llvm-project/clang/test/AST/attr-sized-by-struct-ptrs.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-sized-by-struct-ptrs.c`
Non-`or_null` counterpart for `__sized_by`. It validates the current AST layout for declaration-attribute treatment, anonymous fields, and nested/function-pointer edge cases; future parser or sema fixes are the main risk to this file.
