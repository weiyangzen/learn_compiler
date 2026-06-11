# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/AnalyzerOptions.h

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/AnalyzerOptions.h`
- Purpose: Defines analyzer-wide option enums, the `AnalyzerOptions` storage class, helper parsing APIs for checker options, and inline access to generated checker/package lists.
- Important symbols/configuration: enums `AnalysisConstraints`, `AnalysisDiagClients`, `AnalysisPurgeMode`, `AnalysisInliningMode`, `CXXInlineableMemberKind`, `IPAKind`, `ExplorationStrategyKind`, `UserModeKind`, `CTUPhase1InliningKind`; utility `PositiveAnalyzerOption`; main class `AnalyzerOptions`.
- Dependencies: Includes `Analyses.def`, `AnalyzerOptions.def`, `Checkers.inc`; depends on LLVM containers/string utilities and `PathDiagnostic` consumer options.
- Integration role: Central runtime config object used by checker management, bug reporting, path exploration, CTU, Z3 crosscheck, and diagnostic output. Also exposes `getRegisteredCheckers()` / `getRegisteredPackages()` from generated TableGen output.
- Risks: Public `Config` table is a mutable string map with a TODO saying it should not be public. `isUnknownAnalyzerConfig()` builds and sorts a static flag table; config-name correctness depends on `.def` content. Bitfields and many defaults make construction-sensitive behavior easy to miss.
- Study notes: Checker option APIs (`getCheckerBooleanOption`, `getCheckerIntegerOption`, `getCheckerStringOption`) support package-parent lookup, which matters because `Checkers.td` defines package-level options too.
