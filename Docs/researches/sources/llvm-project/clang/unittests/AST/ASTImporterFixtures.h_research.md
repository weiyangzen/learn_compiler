# Research: sources/llvm-project/clang/unittests/AST/ASTImporterFixtures.h

Source group: `group-006104-c764104b4416`
Grouped report: `Docs/researches/groups/group-006104-c764104b4416_research.md`

## `sources/llvm-project/clang/unittests/AST/ASTImporterFixtures.h`
- Purpose: declares the ASTImporter test harness API and generic helpers for single-node imports, multi-file import sequences, compiler-option parameterization, and import-result assertions.
- Important symbols/config: `CompilerOptionSpecificTest::getCommandLineArgsForLanguage()`, `DefaultTestArrayForRunOptions`, `ASTImporterTestBase`, nested `TU`, `ASTImporterOptionSpecificTestBase`, and `TestImportBase`; utility assertions `isSuccess` and `isImportError`.
- Dependencies: gtest/gmock, AST importer headers, `clang/Testing/CommandLineArgs.h`, LLVM error utilities, local matcher helpers `DeclMatcher.h` and `MatchVerifier.h`.
- Integration role: centralizes how importer tests build `ASTUnit`s, pick declarations by matcher, perform imports, and verify both AST integrity and matcher-level semantic equivalence.
- Risks: heavy template/macro/test-helper layering can obscure failure origin; `testImportSequence()` reuses importers keyed by `(FromAST*, ToAST*)`, so semantics depend on importer state persistence; comments document lifetime constraints that future refactors could violate.
- Study notes: `importNode()` intentionally forces AST traversal and printing after import to surface latent source-location and subtree-import bugs, not just matcher failures.
