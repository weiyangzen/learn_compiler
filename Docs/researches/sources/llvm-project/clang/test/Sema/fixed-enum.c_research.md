# Research: sources/llvm-project/clang/test/Sema/fixed-enum.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/fixed-enum.c`
Cross-language test for enums with fixed underlying types (`enum X : int`). `X`, `Fwd`, and `BadFwd` verify extension/compat warnings in C++03/C++11/ObjC/C11/C23/MS modes plus hard error on redeclaration with a different underlying type. ABI relevance is direct because underlying type is explicit.
