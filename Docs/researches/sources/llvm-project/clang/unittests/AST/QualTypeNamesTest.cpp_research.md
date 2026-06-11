# Research: sources/llvm-project/clang/unittests/AST/QualTypeNamesTest.cpp

Source group: `group-006106-8eb2ac0a0f3c`
Grouped report: `Docs/researches/groups/group-006106-8eb2ac0a0f3c_research.md`

## `sources/llvm-project/clang/unittests/AST/QualTypeNamesTest.cpp`
- Purpose: checks `QualTypeNames.h` helpers on a template-template-parameter case.
- Important symbols: manual lookup of `Foo` and nested alias `type_of_interest`, extraction of `TypeAliasDecl` underlying type, and final call to `TypeName::getFullyQualifiedName(...)`.
- Dependencies/config: `buildASTFromCode`, `DeclarationName`/identifier lookup, and direct type introspection via `TemplateSpecializationType`.
- Integration/risk/study notes: the assertion expects `"T<int>"`, so the test is specifically about preserving template-parameter names in qualified-type rendering rather than resolving them to concrete declarations.
