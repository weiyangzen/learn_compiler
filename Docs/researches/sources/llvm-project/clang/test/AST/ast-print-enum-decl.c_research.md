# Research: sources/llvm-project/clang/test/AST/ast-print-enum-decl.c

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-enum-decl.c`
Purpose: extensive printer regression for enum declarations with attributes in different positions, declaration groups, and fixed underlying types. Important symbols are repeatedly redeclared `enum T`, grouped enum declarators, `DeclGroupAtFileScope`, `DeclGroupInMemberList`, and `fixedEnum : int`; diagnostics around `deprecated` are part of the test contract. Study note: this file documents a known limitation where some attributes are ignored unless placed on the first declaration or definition.
