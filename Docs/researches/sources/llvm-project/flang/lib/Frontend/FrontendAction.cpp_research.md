# Research: sources/llvm-project/flang/lib/Frontend/FrontendAction.cpp

## Purpose
This file implements the common lifecycle for all Flang frontend actions. It binds a `CompilerInstance` to one `FrontendInputFile`, validates input files, prepares per-input parser/preprocessor state, runs shared prescan/parse/semantic helpers, generates runtime type tables, and centralizes fatal diagnostic reporting and output cleanup.

## Important APIs/Data Structures
`FrontendAction::beginSourceFile()`, `execute()`, and `endSourceFile()` are the lifecycle entry points. `setCurrentInput()` records the active `FrontendInputFile`. Shared phase helpers are `runPrescan()`, `runParse()`, `runSemanticChecks()`, and `generateRtTypeTables()`. Error helpers include `reportFatalErrors()`, `reportFatalScanningErrors()`, `reportFatalParsingErrors()`, and `reportFatalSemanticErrors()`. The implementation primarily manipulates `CompilerInstance`, `CompilerInvocation`, parser `Parsing`, `semantics::Semantics`, semantic contexts, and output files.

## Control Flow
`beginSourceFile()` copies the input, rejects non-regular files except stdin, binds the compiler instance, verifies source storage, decides whether to add predefined and command-line macros, enables CUDA Fortran from `.cuf`/`.CUF` inputs, propagates include-line preprocessing, resolves fixed/free form from the input suffix when unspecified, and calls the subclass hook `beginSourceFileAction()`. `execute()` calls the subclass `executeAction()`. `endSourceFile()` clears output files, erasing them if diagnostics contain an error, and then clears the instance/current-input pointers.

`runPrescan()` creates parser options from the invocation and adjusts fixed-form mode per input when needed. `runParse()` invokes parsing and optionally emits non-fatal parsing messages immediately. `runSemanticChecks()` annexes parser messages into a new semantic context, constructs `semantics::Semantics`, runs semantic analysis, and emits semantic messages. `generateRtTypeTables()` builds runtime derived type tables and checks for added semantic errors.

## Dependencies
The file depends on `CompilerInstance`, `FrontendAction` declarations, concrete frontend action declarations, frontend options, plugin registry instantiation, parser parsing support, Clang frontend diagnostics, and LLVM filesystem/VFS support.

## Integration Points
Concrete actions in `FrontendActions.cpp` inherit this lifecycle. `CompilerInstance::executeAction()` drives `beginSourceFile()`, `execute()`, and `endSourceFile()`. `CompilerInvocation` supplies preprocessor, parser, source-form, feature, and diagnostic settings. Parser action helpers and lowering expect successful prescan/parse/sema state established here.

## Risks
Per-input state is mutable, so lifecycle ordering is strict: helpers require a valid bound instance and current input. Failed `beginSourceFile()` must erase outputs and clear state or later actions can observe stale data. Macro predefinition inclusion depends on both `-cpp`/`-nocpp` and suffix-based preprocessing, so changes must preserve that precedence. `runParse()` can either emit parse diagnostics immediately or defer them to semantic ordering; using the wrong mode changes diagnostic order. Output deletion is based on Clang diagnostic error state, so fatal parser/semantic messages must be bridged into that engine.

## Test/Build Signals
Tests should cover missing files, directories as inputs, stdin, suffix-driven preprocessing and CUDA enabling, fixed/free form fallback, prescan/parse/sema failure reporting, diagnostics-as-errors behavior, runtime type table failure, and output erasure on errors. Build signals include `FrontendPluginRegistry` instantiation and compatibility with parser and semantic APIs.
