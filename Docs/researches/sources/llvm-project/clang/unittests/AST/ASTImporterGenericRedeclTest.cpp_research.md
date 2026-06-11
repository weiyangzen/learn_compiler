# Research: sources/llvm-project/clang/unittests/AST/ASTImporterGenericRedeclTest.cpp

Source group: `group-006104-c764104b4416`
Grouped report: `Docs/researches/groups/group-006104-c764104b4416_research.md`

## `sources/llvm-project/clang/unittests/AST/ASTImporterGenericRedeclTest.cpp`
- Purpose: type-parameterized test suite validating redeclaration-chain import behavior for functions, classes, enums, variables, templates, and explicit specializations.
- Important symbols: per-kind descriptor structs (`Function`, `Class`, `EnumClass`, `Variable`, `FunctionTemplate`, `ClassTemplate`, `VariableTemplate`, specialization variants) define prototype/definition snippets and matchers; template fixture `RedeclChain<TypeParam>` provides reusable test bodies; macro `ASTIMPORTER_INSTANTIATE_TYPED_TEST_SUITE` expands the suite across decl kinds and scenarios.
- Dependencies: `ASTImporterFixtures.h`, AST matcher helpers from that fixture stack, gtest parameterization via `DefaultTestValuesForRunOptions`.
- Integration role: verifies that ASTImporter preserves redecl-chain shape, `getPreviousDecl()`, canonical declarations, and definition/prototype identity across repeated and cross-TU imports.
- Risks: large macro-expanded matrix is hard to debug; `CheckPreviousDecl` contains special-case logic for templates and function template specializations, reflecting nonuniform importer behavior; coverage depends on exact matcher selection of first/last decl in each TU.
- Study notes: the most informative paths are `WholeRedeclChainIsImportedAtOnce` and the prototype/definition ordering cases, which show when importer merges versus appends redeclarations.
