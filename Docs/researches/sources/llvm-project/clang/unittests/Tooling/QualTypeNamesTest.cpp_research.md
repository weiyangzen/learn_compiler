# Research: sources/llvm-project/clang/unittests/Tooling/QualTypeNamesTest.cpp

Source group: `group-006129-4088d5f0924a`
Grouped report: `Docs/researches/groups/group-006129-4088d5f0924a_research.md`

## `sources/llvm-project/clang/unittests/Tooling/QualTypeNamesTest.cpp`
Purpose: exhaustive printing-policy tests for `TypeName::getFullyQualifiedName`. Key symbols: `TypeNameVisitor`, `ExpectedQualTypeNames`, `WithGlobalNsPrefix`, and the manual `ASTUnit` template-specialization test for nested templates. Deps: `QualTypeNames.h`, `TestVisitor.h`, AST printing policy/types. Role: fixes output for namespaces, aliases, template expansions, anonymous entities, member pointers, inline namespaces, nullable qualifiers, and explicit template instantiations. Risks/study notes: expected strings are extremely formatting-sensitive; the file doubles as a catalog of tricky type-printing cases and should be read before changing printing policy defaults.
