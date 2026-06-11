# Research: sources/llvm-project/clang/test/Sema/format-strings-no-fixit.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-no-fixit.c`
Regression test that `-fixit` only rewrites literal format strings in the call site, not separately stored format variables. `pr9751` duplicates each case with a named constant and a literal, and `CHECK` confirms only the literal forms are changed. Integration role is conservative fix-it scope control.
