# Research: sources/llvm-project/flang/include/flang/Frontend/FrontendActions.h

## Purpose
This header declares Flang's concrete frontend actions, grouped by how far they advance through prescan, parse, semantic analysis, and code generation. It connects `ActionKind`-style driver choices to `FrontendAction` subclasses.

## Important APIs/Data Structures
Action classes include initialization/testing actions, prescan-only actions, prescan-and-parse debug actions, prescan-and-sema actions, plugin parse-tree actions, debug actions that run despite semantic errors, and `CodeGenAction` subclasses. `BackendActionTy` enumerates backend emission targets: assembly, object, bitcode, LLVM IR, FIR, and HLFIR. `CodeGenAction` owns MLIR context/module and LLVM context/module state.

## Control Flow
Each action overrides `executeAction()` and sometimes `beginSourceFileAction()`. Prescan/parse/sema base actions perform prerequisite phases before subclasses dump, unparse, query, or emit outputs. `CodeGenAction` runs prescan, parse, semantic checks, lowers to MLIR, optionally lowers HLFIR/FIR, generates LLVM IR, runs optimization, and emits the selected backend artifact.

## Dependencies
The file depends on `FrontendAction.h`, parser helper declarations, MLIR builtin operation ownership, LLVM string refs, and LLVM modules. Implementation dependencies are intentionally hidden behind declarations.

## Integration Points
`CompilerInstance` executes these actions. `CompilerInvocation::FrontendOptions::programAction` selects among them in frontend tooling. `PluginParseTreeAction` integrates with `FrontendPluginRegistry` and exposes parser access plus output file creation for plugins.

## Risks
Action grouping encodes compiler phase ordering; placing behavior in the wrong base class can skip required diagnostics or semantic setup. Debug actions that continue after semantic errors are explicitly for development and can observe invalid state. Codegen actions own both MLIR and LLVM modules, so resource cleanup and transition ordering are important.

## Test/Build Signals
Driver tests should verify each action kind reaches the expected phase and output format. Codegen tests should cover FIR, HLFIR, LLVM IR, bitcode, object, and assembly actions, plus error cleanup when prescan/parse/sema/lowering fails.
