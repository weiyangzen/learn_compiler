# Research: sources/llvm-project/clang/lib/FrontendTool/CMakeLists.txt

Source group: `group-004920-c5b1d44ce371`
Grouped report: `Docs/researches/groups/group-004920-c5b1d44ce371_research.md`

## `sources/llvm-project/clang/lib/FrontendTool/CMakeLists.txt`
Purpose: builds the `clangFrontendTool` library containing compiler-invocation execution support. Important configuration is `LLVM_LINK_COMPONENTS`, the base `link_libs`, optional `deps`/libraries for `CLANG_ENABLE_CIR`, optional `clangStaticAnalyzerFrontend` under `CLANG_ENABLE_STATIC_ANALYZER`, and the `add_clang_library(clangFrontendTool ...)` target. Dependencies are primarily `clangFrontend`, codegen, driver, options, rewrite frontend, ExtractAPI, SSAF libraries, and optionally MLIR/CIR pieces; integration role is the linkage layer for `ExecuteCompilerInvocation.cpp`. Study notes: CIR support injects MLIR include paths and generated deps, so build behavior changes materially with feature toggles.
