# Research: sources/llvm-project/clang-tools-extra/clangd/Compiler.cpp

## Purpose
This file implements shared clang compiler setup utilities for clangd parsing, preamble building, and code completion. It converts normalized compile commands into `CompilerInvocation`, disables unsupported or dangerous frontend options, prepares `CompilerInstance` objects over clangd's VFS/remapped buffer model, and provides an ignored-diagnostics consumer.

## Important APIs and Data Structures
Implemented APIs are `IgnoreDiagnostics::log()`, `IgnoreDiagnostics::HandleDiagnostic()`, `allowCrashPragmasForTest()`, `disableUnsupportedOptions()`, `buildCompilerInvocation()`, and `prepareCompilerInstance()`. Core data structures are clang `CompilerInvocation`, `CompilerInstance`, `PrecompiledPreamble`, `DiagnosticConsumer`, `ThreadsafeFS` views, and remapped main-file memory buffers.

## Control Flow
`buildCompilerInvocation()` takes `ParseInputs.CompileCommand.CommandLine`, prepends `-Xclang -no-round-trip-args`, creates diagnostics over a VFS view rooted at the compile command directory, requests recovery on errors, disables PCH probing, creates the invocation, enables parsing/retaining comments, disables unsupported options, and returns it. `disableUnsupportedOptions()` strips verify diagnostics, dependency outputs, implicit PCH use/generation, debug crash pragmas unless test-enabled, unknown module container formats, plugins, codegen actions, and sanitizer/profile file lists. `prepareCompilerInstance()` remaps the main buffer directly or through `PrecompiledPreamble::OverridePreamble()`, creates VFS, diagnostics, file manager, and target, then transfers buffer lifetime to clang remapped-file storage.

## Dependencies
The implementation depends on clang driver invocation creation, frontend/compiler/preprocessor options, target creation, PCH container operations, `PrecompiledPreamble`, `ThreadsafeFS`, and clangd logging. It assumes callers have already run compile-command mangling.

## Integration Points
`Preamble`, `ParsedAST`, and `CodeComplete.cpp` use these helpers to run clang over draft contents. `ParseInputs` from `Compiler.h` carries compile command, VFS, file contents, index, clang-tidy provider, feature modules, and module builder state. Diagnostics are either ignored/logged here or provided by higher-level parsing code.

## Risks
Remapped buffer ownership is delicate: `prepareCompilerInstance()` passes a raw buffer pointer to clang and releases only after successful setup. Unsupported option disabling must be kept current as new clang frontend options introduce filesystem writes, codegen, plugins, or crash behaviors. `createInvocation()` is asked to recover on errors, so malformed flags may still yield partial invocations. Enabling comment parsing and retaining system-header comments improves docs but can affect performance.

## Test and Build Signals
Tests should cover empty command rejection, VFS use, malformed flag recovery, disabled dependency/PCH/plugin/codegen options, crash pragma test override, preamble and non-preamble remapping, failed target creation, and comment parsing options. Build failures are likely around clang invocation or frontend option API drift.
