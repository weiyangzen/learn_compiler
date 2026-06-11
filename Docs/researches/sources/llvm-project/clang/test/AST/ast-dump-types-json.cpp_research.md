# Research: sources/llvm-project/clang/test/AST/ast-dump-types-json.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-types-json.cpp`
Purpose: exercises JSON dumping for a representative spread of type nodes and sugar: elaborated/qualified record types, macro-qualified calling convention types, member function/data pointers, printed qualifiers in function prototypes, and `UsingShadowDecl` plumbing. Important symbols are `TestElaboratedType1/2`, `CDECL`, `TestMacroQualifiedType`, `TestMemberFunctionPointerType`, `TestMemberDataPointerType`, `TestQualTypePrinting`, and `TestNamespaceWithUsingShadowType`. Risks/study notes: good reference for JSON type nesting order; brittle to dumper schema changes and source offsets.
