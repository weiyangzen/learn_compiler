# Research: sources/llvm-project/clang/unittests/StaticAnalyzer/Reusables.h

Source group: `group-006128-9abc8b90403a`
Grouped report: `Docs/researches/groups/group-006128-9abc8b90403a_research.md`

## `sources/llvm-project/clang/unittests/StaticAnalyzer/Reusables.h`
- Purpose: shared test utilities for Static Analyzer unit tests: AST lookup helpers, an `ExprEngine`-constructing `ASTConsumer`, and expected-diagnostic comparison types.
- Important symbols: `findNode`, `findDeclByName`, `ExprEngineConsumer`, `ExpectedLocationTy`, `ExpectedRangeTy`, `ExpectedPieceTy`, `ExpectedDiagTy`, `VerifyPathDiagnosticConsumer`.
- Dependencies/integration: wraps `CheckerManager`, `CrossTranslationUnitContext`, `AnalysisManager`, `ExprEngine`, AST matchers, and gtest assertions. Consumers in other tests subclass `ExprEngineConsumer` instead of reconstructing analyzer plumbing.
- Integration role: provides a stable miniature analyzer harness for internal tests and a structured way to verify `PathDiagnostic` contents.
- Risks/study notes: helper assertions are mostly raw `assert`, so misuse can terminate tests abruptly; `ExprEngineConsumer` hardcodes `ExprEngine::Inline_Regular`, which matters for tests assuming inlining behavior.
