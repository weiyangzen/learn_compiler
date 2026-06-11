# Research: sources/llvm-project/clang/test/Sema/format-strings-enum.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-enum.c`
Format-check test for ordinary enums and forward-declared enum pointers. `TestEnum`, `LongEnum`, and `forward_declared` cases verify that format warnings use the enum’s underlying/promoted type, and that incomplete enum pointers are treated as pointers for `%p` but not integer formats. Integration role is enum-aware variadic format diagnostics across C/C++/ObjC.
