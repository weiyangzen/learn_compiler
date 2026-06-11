# Research: sources/llvm-project/clang/test/Sema/extern-redecl.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/extern-redecl.c`
Test for scope and type merging of `extern` declarations, especially arrays and library builtins. Symbols `a16`, `PR10013_x`, `test2_array`-`test6_array*`, and builtin redeclarations of `abort/malloc/calloc` drive the cases. Integration role is block-scope `extern` visibility, incomplete-array propagation, and builtin redeclaration diagnostics.
