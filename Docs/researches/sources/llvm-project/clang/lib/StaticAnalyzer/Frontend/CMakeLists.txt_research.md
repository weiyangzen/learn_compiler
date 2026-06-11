# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/CMakeLists.txt

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Frontend/CMakeLists.txt`
Purpose: builds `clangStaticAnalyzerFrontend` from analyzer frontend sources and exposes generated checker headers via `include_directories`. Important configuration: links against `clangAST`, `clangAnalysis`, `clangCrossTU`, `clangFrontend`, `clangStaticAnalyzerCheckers`, `clangStaticAnalyzerCore`, and depends on `omp_gen` plus `ClangDriverOptions`. Integration role: this is the frontend library boundary that pulls together AST/driver/frontend pieces with analyzer core/checkers. Study notes/risk: build dependency on generated checkers directory and `ClangDriverOptions` means registry/help/frontend code is sensitive to tablegen/driver option generation ordering.
