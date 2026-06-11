# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CMakeLists.txt

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CMakeLists.txt`
- Purpose: defines the `clangStaticAnalyzerCheckers` library build, source membership, link dependencies, and generated-build dependencies.
- Important symbols/configuration: `LLVM_LINK_COMPONENTS` includes `FrontendOpenMP`, `Support`, `TargetParser`; `add_clang_library(clangStaticAnalyzerCheckers ...)` enumerates the checker source files in this component and links `clangAST`, `clangASTMatchers`, `clangAnalysis`, `clangBasic`, `clangLex`, `clangStaticAnalyzerCore`; depends on `omp_gen` and `ClangDriverOptions`.
- Dependencies: CMake, LLVM/Clang target/link infrastructure.
- Integration role: authoritative build manifest for the checker library; the files analyzed above are compiled into this target via this list.
- Risks: checker inclusion/exclusion is build-manifest-driven, so source presence alone is not enough; misordered or missing entries would affect library composition.
- Study notes: this file is the quickest way to see which checkers belong to the library and what core Clang libraries they are expected to link against.
