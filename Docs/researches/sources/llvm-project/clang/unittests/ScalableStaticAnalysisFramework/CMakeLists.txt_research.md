# Research: sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/CMakeLists.txt

Source group: `group-006125-0a09cce09b5c`
Grouped report: `Docs/researches/groups/group-006125-0a09cce09b5c_research.md`

## `sources/llvm-project/clang/unittests/ScalableStaticAnalysisFramework/CMakeLists.txt`
- Purpose: defines the `ClangScalableAnalysisTests` test target for SSAF.
- Important configuration: uses `add_distinct_clang_unittest`; aggregates extractor, model, serialization, registry, frontend, WPA, and analysis tests. Links SSAF-specific libraries plus `clangAST`, `clangASTMatchers`, `clangFrontend`, `clangSerialization`, `clangTooling`; LLVM components `FrontendOpenMP`, `Support`.
- Integration role: shows SSAF tests are built as a consolidated suite spanning both TU-level and whole-program components.
- Risks/study notes: the file list documents subsystem boundaries and test organization; adding new SSAF subsystems likely requires explicit inclusion here.
