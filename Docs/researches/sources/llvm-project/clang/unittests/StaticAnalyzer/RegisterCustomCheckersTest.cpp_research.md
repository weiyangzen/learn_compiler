# Research: sources/llvm-project/clang/unittests/StaticAnalyzer/RegisterCustomCheckersTest.cpp

Source group: `group-006128-9abc8b90403a`
Grouped report: `Docs/researches/groups/group-006128-9abc8b90403a_research.md`

## `sources/llvm-project/clang/unittests/StaticAnalyzer/RegisterCustomCheckersTest.cpp`
- Purpose: exercises static registration of custom analyzer checkers and the dependency-resolution rules for strong and weak checker dependencies.
- Important symbols: `CustomChecker`, `LocIncDecChecker`, `CheckerRegistrationOrderPrinter`, `UNITTEST_CHECKER` macro, `Registry.addChecker`, `Registry.addDependency`, `Registry.addWeakDependency`.
- Dependencies/integration: uses `AnalysisASTConsumer`/`CheckerRegistry` registration callbacks and inspects enabled-checker order through `CheckerRegistryData::printEnabledCheckerList()` inside a synthetic bug report.
- Coverage: includes basic manual registration, `check::Location` callback plumbing, unsatisfied strong dependency behavior, weak dependency ordering/transitivity, and weak-vs-strong interaction cases.
- Risks/study notes: `addLocIncDecChecker` registers `CustomChecker` under `"test.LocIncDecChecker"` instead of `LocIncDecChecker`; the test still passes because it only asserts successful analysis, so this file contains a weak/possibly misleading coverage point. Function names like `addDep` are overloaded between macro-generated and consumer-registration helpers, which is legal but easy to misread.
