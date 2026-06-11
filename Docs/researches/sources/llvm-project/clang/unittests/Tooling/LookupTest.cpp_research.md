# Research: sources/llvm-project/clang/unittests/Tooling/LookupTest.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/LookupTest.cpp`
Purpose: validates `tooling::replaceNestedName` for refactoring lookups. Key symbols: `GetDeclsVisitor`, `DeclStack`, lambdas `replaceCallExpr` and `replaceTypeLoc`, and many namespace/using scenarios. Deps: `Refactoring/Lookup.h`, `TestVisitor.h`, `TypeLoc`. Role: specifies how rename/refactoring chooses the shortest unambiguous replacement qualification for functions and types. Risks/study notes: this is mostly ambiguity-resolution coverage; there is no negative diagnostics coverage, so it documents successful shortening rules more than failure semantics.
