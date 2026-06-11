# Research: sources/llvm-project/clang/test/Index/file-refs.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/file-refs.cpp`
Purpose: C++ reference-query coverage for namespaces, classes, constructors, overloaded functions, template type parameters, typedefs, and constructor calls through aliases. Risk/study: it highlights distinctions between `TypeRef`, `CallExpr`, `NamespaceRef`, and typedef-mediated construction, which are easy places for tooling regressions.
