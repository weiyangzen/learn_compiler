# Research: sources/llvm-project/clang-tools-extra/clang-tidy/plugin/ClangTidyPlugin.cpp

## Purpose
This plugin source exposes clang-tidy checks through a standalone plugin entry point. It provides module registration and the LLVM plugin metadata needed for dynamic loading. The file is 88 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidy.h"`, `"../ClangTidyDiagnosticConsumer.h"`, `"../ClangTidyModule.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Frontend/FrontendPluginRegistry.h"`, `"clang/Frontend/MultiplexConsumer.h"`
- declares `class ClangTidyPluginAction : public PluginASTAction`
- declares `class WrapConsumer : public MultiplexConsumer`
- defines methods: `DiagnosticIDs::create`, `std::move`
- stores state/configuration fields: `std::vector<std::unique_ptr<ASTConsumer>> Vec;`; `std::unique_ptr<ClangTidyContext> Context;`; `volatile int ClangTidyPluginAnchorSource = 0;`

## Control flow
- Control is mostly declarative: declarations are consumed by the paired implementation, module registry, or build system.

## Dependencies
- source-level include dependency `"../ClangTidy.h"`
- source-level include dependency `"../ClangTidyDiagnosticConsumer.h"`
- source-level include dependency `"../ClangTidyModule.h"`
- source-level include dependency `"clang/Frontend/CompilerInstance.h"`
- source-level include dependency `"clang/Frontend/FrontendPluginRegistry.h"`
- source-level include dependency `"clang/Frontend/MultiplexConsumer.h"`

## Integration points
- defines an anchor variable to force linker retention of the module registration object.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/plugin/ClangTidyPlugin.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- option parsing should be tested with default and configured `.clang-tidy` values.
