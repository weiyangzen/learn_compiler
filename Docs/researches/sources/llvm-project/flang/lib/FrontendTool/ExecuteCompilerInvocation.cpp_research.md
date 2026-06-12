# Research: sources/llvm-project/flang/lib/FrontendTool/ExecuteCompilerInvocation.cpp

## Purpose
This file implements the frontend-tool execution entry point. It honors help/version requests, loads frontend and LLVM pass plugins, parses deferred LLVM/MLIR command-line options, enables optimization remark diagnostics, creates the concrete frontend action selected by `CompilerInvocation`, and asks `CompilerInstance` to execute it.

## Important APIs/Data Structures
`executeCompilerInvocation(CompilerInstance *flang)` is the public entry point. `createFrontendAction()` maps `FrontendOptions::programAction` to concrete action objects. `updateDiagEngineForOptRemarks()` changes diagnostic severities for requested `-R` groups, and `emitUnknownDiagWarning()` reports invalid remark options. It uses `FrontendPluginRegistry`, `llvm::PassPlugin`, LLVM command-line parsing, MLIR pass/context/asm option registration, and Clang diagnostic option groups.

## Control Flow
Execution first handles `-help` and `-version` without creating an action. It then loads dynamic frontend plugins from `FrontendOptions::plugins` and LLVM pass plugins from `CodeGenOptions::LLVMPassPlugins`, reporting load errors. Deferred `-mllvm` options are parsed after pass plugins are loaded. Deferred `-mmlir` options register Flang pipelines and MLIR command-line options before parsing. If argument processing has already produced diagnostics, execution stops. Otherwise, remark diagnostic groups are enabled or disabled, a concrete action is created, and `CompilerInstance::executeAction()` runs it.

For plugin actions, `createFrontendAction()` scans `FrontendPluginRegistry` for the requested action name, instantiates a `PluginParseTreeAction`, or reports an error if no plugin matches.

## Dependencies
The file depends on Flang compiler instance, frontend actions, plugin registry, FIR pass pipeline registration, MLIR context/pass/asm command-line hooks, Clang frontend diagnostics and option tables, LLVM option definitions, dynamic/pass plugin support, bury pointer support, and LLVM command-line parsing.

## Integration Points
`CompilerInvocation.cpp` populates the action kind, plugin paths, LLVM/MLIR passthrough arguments, and remark option strings consumed here. `FrontendActions.cpp` supplies the concrete action classes. `FrontendAction.cpp` and `CompilerInstance` run the selected action lifecycle after creation. The CMake target `flangFrontendTool` links the libraries needed for this entry point.

## Risks
The order of plugin and command-line parsing matters: `-mllvm` and `-mmlir` are intentionally parsed after plugins are loaded so plugin options can be recognized. MLIR option parsing must register Flang pipelines before pass manager command-line options. Unknown remark options return after the first warning, so multiple bad `-R` flags may not all be reported. If plugin loading reports diagnostics, the later error check prevents action execution. Action mapping must stay synchronized with the `ProgramAction` enum and option parser.

## Test/Build Signals
Tests should cover help/version early exits, every `ProgramAction` mapping, missing frontend plugin names, frontend plugin load failures, LLVM pass plugin load failures, `-mllvm` and `-mmlir` option timing, invalid and disabled `-R` groups, and no action execution after argument diagnostics. Build signals include registry instantiation, pass plugin APIs, MLIR command-line registration APIs, and Clang option table availability.
