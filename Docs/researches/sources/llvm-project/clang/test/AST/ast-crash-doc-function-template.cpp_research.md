# Research: sources/llvm-project/clang/test/AST/ast-crash-doc-function-template.cpp

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-crash-doc-function-template.cpp`
Purpose: crash-regression test for documentation handling when a documented member function triggers implicit instantiation of a documented function template. The split-file setup creates `t.h`/`t.cpp`; `MyClass::Bar` calls `Foo<int>()`, and the only assertion is that `-Wdocumentation -ast-dump-all` reaches `TranslationUnitDecl` without crashing. Integration is doc comment attachment plus template instantiation; study note: this is intentionally minimal and protects stability more than exact AST content.
