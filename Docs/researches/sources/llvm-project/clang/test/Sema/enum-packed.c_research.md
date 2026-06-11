# Research: sources/llvm-project/clang/test/Sema/enum-packed.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/enum-packed.c`
No-diagnostics test for `__attribute__((packed))` enums participating in `switch`. `enum E` and `test_E` ensure packed underlying choice does not break case handling. ABI relevance is the packed enum type selection.
