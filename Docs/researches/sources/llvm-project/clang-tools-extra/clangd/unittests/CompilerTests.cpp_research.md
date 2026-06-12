# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/CompilerTests.cpp

## Purpose

This file tests `buildCompilerInvocation()` sanitization and diagnostic behavior. It ensures clangd removes or neutralizes flags that are unsafe, noisy, or unsuitable for editor parsing.

## Important APIs and Data Structures

- `buildCompilerInvocation()` converts `ParseInputs` into a Clang `CompilerInvocation`.
- `TestTU`, `MockFS`, `IgnoreDiagnostics`, and `StoreDiags` provide synthetic source, files, and diagnostic capture.
- Clang option structures under test include `PreprocessorOptions`, `DependencyOutputOptions`, and `FrontendOptions`.
- `Config::Diagnostics.Suppress` is used to filter known diagnostic IDs.

## Control Flow

Tests mutate `TestTU::ExtraArgs`, build compiler invocations, and inspect resulting option fields. They verify PCH-related options are cleared, debug pragmas do not crash parsing, show-includes output is disabled, plugins and plugin actions are dropped, empty command lines return `nullptr`, and configured diagnostic suppression removes expected driver diagnostics.

## Dependencies

The file depends on `Compiler.h`, `Config.h`, `Diagnostics.h`, `TestTU.h`, Clang frontend/dependency/preprocessor option headers, and gtest/gmock.

## Integration Points

`buildCompilerInvocation()` is a central dependency for AST builds, preambles, diagnostics, completion, and indexing. Sanitization here protects clangd from user compile commands that are valid for builds but unsuitable for long-running editor services.

## Risks

PCH, plugin, debug, and dependency-output flags can trigger crashes, unwanted side effects, or noisy output if not filtered. Diagnostic suppression must filter intended diagnostics without hiding unrelated failures. Empty command handling must be null-safe for callers.

## Test and Build Signals

Passing tests show clangd can build safe compiler invocations from hostile or build-system-oriented commands. Failures may produce crashes, loaded plugins, unexpected include output, or leaked diagnostics in editor workflows.
