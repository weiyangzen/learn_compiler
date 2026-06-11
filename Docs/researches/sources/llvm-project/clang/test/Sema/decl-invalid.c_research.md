# Research: sources/llvm-project/clang/test/Sema/decl-invalid.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/decl-invalid.c`
Negative parsing/Sema test for malformed declarations under plain `-verify`. It probes anonymous `union`/`struct` misuse, empty declarations, file-scope `register`, and the “double diagnostic” path mentioned in the comment; integration role is ensuring parser recovery emits the right primary errors plus companion warnings. Risk is recovery-order brittleness because one malformed declaration can shift later diagnostics.
