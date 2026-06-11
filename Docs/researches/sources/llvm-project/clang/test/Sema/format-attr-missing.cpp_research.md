# Research: sources/llvm-project/clang/test/Sema/format-attr-missing.cpp

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-attr-missing.cpp`
C++23 member-function variant of missing-format-attribute inference. `S1::fn1`-`fn5` cover ordinary members, explicit-object-parameter (`this S1& self`) syntax, and `va_list` forwarding to an annotated member `print`. Integration role is correct parameter-index accounting when an implicit or explicit object parameter exists.
