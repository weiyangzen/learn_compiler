# Research: sources/llvm-project/clang/test/Sema/err-decl-block-extern-no-init.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/err-decl-block-extern-no-init.c`
Focused error test that block-scope `extern` declarations with linkage cannot have initializers. Globals `x/y` and functions `foo/bar` provide the two cases. Integration role is statement-scope declaration validation.
