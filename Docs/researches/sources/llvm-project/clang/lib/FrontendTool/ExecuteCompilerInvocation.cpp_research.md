# Research: sources/llvm-project/clang/lib/FrontendTool/ExecuteCompilerInvocation.cpp

Source group: `group-004920-c5b1d44ce371`
Grouped report: `Docs/researches/groups/group-004920-c5b1d44ce371_research.md`

## `sources/llvm-project/clang/lib/FrontendTool/ExecuteCompilerInvocation.cpp`
Purpose: central dispatcher that maps `FrontendOptions::ProgramAction` to a concrete `FrontendAction`, handles help/version/plugin/LLVM/MLIR option setup, and executes the action. Important symbols are `CreateFrontendBaseAction()`, `CreateFrontendAction()`, and `ExecuteCompilerInvocation()`, plus wrappers like `HLSLFrontendAction`, `FixItRecompile`, `WrappingExtractAPIAction`, `ASTMergeAction`, and SSAF TU summary extraction. Dependencies are broad across frontend actions, plugins, codegen, analyzer help, ExtractAPI, rewrite actions, and optional CIR/MLIR; integration role is the top-level `cc1` execution path. Risks/study notes: feature gates are strict (`-emit-cir` hard-fails without `-fclangir`/CIR build), plugin lookup only accepts registered names, LLVM/MLIR command-line options are parsed globally after plugins load, and the function intentionally ignores errors emitted before entry by comparing the error count delta.
