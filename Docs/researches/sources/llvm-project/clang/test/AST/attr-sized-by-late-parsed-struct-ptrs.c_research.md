# Research: sources/llvm-project/clang/test/AST/attr-sized-by-late-parsed-struct-ptrs.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-sized-by-late-parsed-struct-ptrs.c`
Late-parse regression for `__sized_by`, mirroring the `counted_by` file. It verifies decl-position attributes can resolve `count` even through anonymous-field indirection and documents that type-position parsing is still not late parsed.
