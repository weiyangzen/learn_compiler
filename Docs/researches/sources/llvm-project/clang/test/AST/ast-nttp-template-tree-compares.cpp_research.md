# Research: sources/llvm-project/clang/test/AST/ast-nttp-template-tree-compares.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-nttp-template-tree-compares.cpp`
Purpose: semantic diagnostics test for class-type non-type template parameters and tree comparison of template arguments. Important symbols are `metre`, `second`, `divided_units`, and `quantity`; the expected-error/notes ensure `quantity<divided_units<...>{}>` is not convertible to `quantity<metre{}>`. Integration role: this is not an AST dump test but a front-end comparison/diagnostic regression for structural NTTP identity.
