# Research: sources/llvm-project/clang/test/AST/attr-counted-by-struct-ptrs.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-counted-by-struct-ptrs.c`
Parallel to the previous file but for `__counted_by`. It captures the same important edge cases: anonymous-field indirection, type-position spelling being treated as declaration attributes, nested-pointer misattachment, and function-pointer acceptance that should likely be rejected; risk is that future fixes will intentionally break these expectations.
