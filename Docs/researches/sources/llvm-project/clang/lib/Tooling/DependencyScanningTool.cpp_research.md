# Research: sources/llvm-project/clang/lib/Tooling/DependencyScanningTool.cpp

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/DependencyScanningTool.cpp`
Provides the public tooling bridge around dependency scanning workers, handling both driver-style and `-cc1` command lines. Important pieces are `buildCompilation`/`buildCC1CommandLine`, `computeDependencies` dispatch, `MakeDependencyPrinterConsumer` for makefile deps, TU-buffer/by-name overlay VFS helpers, and `CompilerInstanceWithContext` for reusable by-name module scans with preserved preprocessor state. It integrates driver, frontend, preprocessor, and dependency-scanning subsystems to expose makefile deps, P1689 module deps, TU deps, and module-by-name queries. Risks center on stateful reuse: `SrcLocOffset` bounded by `MaxNumOfQueries`, manual PP callback lifecycle, diagnostics reset requirements, fake in-memory inputs for unique source locations, and driver/cc1 divergence when reconstructing frontend invocations.
