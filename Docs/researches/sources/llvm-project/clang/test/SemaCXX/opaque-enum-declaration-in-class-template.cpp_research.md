# Research: sources/llvm-project/clang/test/SemaCXX/opaque-enum-declaration-in-class-template.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/opaque-enum-declaration-in-class-template.cpp`
Regression suite for opaque enum declarations inside templates, especially promotion-type setup on instantiated enums (Issue 117960). `S1`..`S15` cover fixed underlying types, promotions, scoped vs unscoped enums, redeclarations, deprecation, `packed`, invalid underlying types, and local-class cases. Integration is template instantiation of `EnumDecl`, integral promotions, and redeclaration checking; high risk because this area previously crashed.
