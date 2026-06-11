# Research: sources/llvm-project/clang/unittests/AST/ASTImporterVisibilityTest.cpp

Source group: `group-006105-e3ee82c7a4a7`
Grouped report: `Docs/researches/groups/group-006105-e3ee82c7a4a7_research.md`

## `sources/llvm-project/clang/unittests/AST/ASTImporterVisibilityTest.cpp`
- Purpose: parameterized unit tests for `ASTImporter` visibility/linkage behavior, checking when imported declarations should form redeclaration chains versus remain separate.
- Important symbols: small matcher factories like `GetFunPattern`, `GetVarPattern`, `GetClassPattern`; fixture templates `ImportVisibilityChain<PatternFactory>` and `ImportVisibility<PatternFactory>`; string fixtures such as `ExternF`, `StaticF`, `AnonF`, etc.
- Test structure: `TypedTest_ImportChain()` verifies same-visibility duplicate declarations import into a previous-decl chain; `TypedTest_ImportAfter*` and `*WithMerge` variants distinguish pure import-chain linking from merge-by-identity cases where `ToF0 == ToF1`.
- Dependencies/integration: relies on `ASTImporterFixtures.h`, `DeclMatcher` helpers, AST matchers, gtest `Combine`, and `DefaultTestValuesForRunOptions`; runs under `Lang_CXX14`.
- Risks/study notes: comments document C vs C++ differences for tentative definitions and variable forward declarations; enums/typedefs use merge-path tests instead of plain redecl chaining, so importer semantics are intentionally type-specific.
