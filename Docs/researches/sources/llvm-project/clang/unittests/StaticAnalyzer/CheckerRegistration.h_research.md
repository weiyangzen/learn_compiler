# Research: sources/llvm-project/clang/unittests/StaticAnalyzer/CheckerRegistration.h

Source group: `group-006127-8ae6a91d0c22`
Grouped report: `Docs/researches/groups/group-006127-8ae6a91d0c22_research.md`

## `sources/llvm-project/clang/unittests/StaticAnalyzer/CheckerRegistration.h`
- Purpose: shared harness for registering custom analyzer checkers and capturing diagnostics in unit tests.
- Important symbols: `OnlyWarningsDiagConsumer`, `PathDiagConsumer`, `AddCheckerFn`, variadic `addChecker`, templated `TestAction`, and `runCheckerOnCode{,WithArgs}` helpers using the current gtest name as filename.
- Dependencies/integration: central test infrastructure for many analyzer tests; wraps `CreateAnalysisConsumer`, checker registration, and diagnostic formatting.
- Risks/study notes: diagnostic output intentionally normalizes to stable text, but path-event ordering/selection still depends on analyzer behavior. This header is the main reusable bridge for analyzer-focused tests in this subset.
