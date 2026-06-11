# Research: sources/llvm-project/clang/test/Sema/format-strings-fixit-ssize_t.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-fixit-ssize_t.c`
Fix-it regression for replacing wrong `%f` specifiers with `%zd` for `ssize_t` in both `printf` and `scanf`. `test` is simple, and `FileCheck` validates the rewritten source. Integration role is automated format-fix generation for signed size types.
