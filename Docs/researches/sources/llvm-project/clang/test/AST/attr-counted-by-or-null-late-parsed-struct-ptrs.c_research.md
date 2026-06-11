# Research: sources/llvm-project/clang/test/AST/attr-counted-by-or-null-late-parsed-struct-ptrs.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/attr-counted-by-or-null-late-parsed-struct-ptrs.c`
Same structure as the previous file, but for `__counted_by_or_null`. It verifies late parsing resolves field references in decl-attribute position and preserves the known TODO for type-attribute parsing; study note: compare this with the non-late-parsed variant to understand current attachment semantics.
