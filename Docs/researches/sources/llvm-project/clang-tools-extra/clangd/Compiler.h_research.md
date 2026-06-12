# Research: sources/llvm-project/clang-tools-extra/clangd/Compiler.h

## Purpose
This header defines shared inputs and utility functions for invoking clang inside clangd. It is the common setup contract for parsing ASTs, building preambles, and running code completion.

## Important APIs and Data Structures
`IgnoreDiagnostics` is a `DiagnosticConsumer` that logs ignored diagnostics. `ParseOptions` controls preamble forwarding-function parsing, Objective-C import insertions, and skipping preamble build. `ParseInputs` carries the compile command, `ThreadsafeFS`, draft contents, version, rebuild flag, optional index, parse options, clang-tidy provider, feature modules, and modules manager. Function declarations include `disableUnsupportedOptions()`, `buildCompilerInvocation()`, `prepareCompilerInstance()`, and `allowCrashPragmasForTest()`.

## Control Flow
Callers fill `ParseInputs`, build a `CompilerInvocation`, optionally adjust it for a preamble/code-completion mode, and pass it to `prepareCompilerInstance()` with a main-file buffer and VFS. The resulting `CompilerInstance` is consumed by a frontend action such as syntax-only parsing or code completion.

## Dependencies
The header depends on clang frontend `CompilerInstance`, `PrecompiledPreamble`, clang tooling compile-command types, clangd `FeatureModule`, `ModulesBuilder`, `TidyProvider`, index interfaces, and `ThreadsafeFS`.

## Integration Points
This file sits below `ParsedAST`, `Preamble`, and `CodeComplete`. It receives compile commands already normalized by `CompileCommands` and exposes parse-time knobs used by config, include insertion, clang-tidy, feature modules, and module management.

## Risks
`ParseInputs` stores raw pointers to services such as filesystem, index, feature modules, and modules manager; callers must ensure lifetimes cover parsing. The utility functions hide many clang frontend assumptions, so new features that require different invocation behavior must update both declaration and implementation. Skipping preamble build or forcing rebuild can significantly affect latency and correctness.

## Test and Build Signals
Builds verify API compatibility across clang frontend and clangd parser users. Tests should exercise invocation construction, preamble override behavior, diagnostic handling, parse option propagation, and integration with virtual filesystems and modules.
