# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/PrerequisiteModulesTest.cpp

## Purpose
This file tests clangd's prerequisite C++20 module discovery, build, reuse, and cache behavior. It covers non-modular files, module dependency graphs, command mangling, transitive imports, parsed AST/code completion/signature help integration, scanning cache, header dependency invalidation, prebuilt module files, duplicate module names, response files, persistent BMI cache reuse/GC/locking, project-root selection, and imports reached through includes.

## Important APIs/Data Structures
- `ModulesBuilder::buildPrerequisiteModulesFor()` produces prerequisite module information for a source file.
- `PrerequisiteModules::adjustHeaderSearchOptions()` and `canReuse()` are repeatedly validated.
- `ProjectModules` is wrapped by `GlobalScanningCounterProjectModules` to count global scanning.
- `MockDirectoryCompilationDatabase`, `PerFileModulesCompilationDatabase`, and `ModuleUnitRootCompilationDatabase` create test files and compile commands under a temporary directory.
- `ParseInputs`, `buildCompilerInvocation()`, `buildPreamble()`, `ParsedAST::build()`, `codeComplete()`, and `signatureHelp()` provide end-to-end clangd feature coverage.
- `HeaderSearchOptions::PrebuiltModuleFiles` is the main observable output for built/reused BMIs.

## Control Flow
The fixture creates a unique real directory and removes it after each test. Tests write module/interface/header/use files into that directory through custom compilation databases, then invoke `ModulesBuilder`. Basic tests assert empty module sets for non-modular or dependency-free sources and populated prebuilt module mappings for imports. Reuse tests mutate unrelated and related files to validate invalidation. End-to-end tests attach `ModulesBuilder` to `ParseInputs` and confirm imported declarations are visible in AST, completion, and signature help. Cache tests check shared scanning, duplicate module-name disambiguation, response-file expansion, relative prebuilt paths, persistent cache publication, corruption recovery, lock creation, garbage collection, and module imports hidden in included headers.

## Dependencies
The test depends on clangd module/project/build APIs, code completion, compiler and TestTU utilities, path/threadsafe filesystem helpers, Clang tooling, LLVM filesystem/process/command-line/chrono utilities, and gtest/gmock. The whole file is skipped on Windows via `#ifndef _WIN32`.

## Integration Points
This suite is a broad integration test for clangd's modules pipeline: compile-command discovery, project module scanning, BMI building, header search option injection, preamble/AST consumers, feature requests, filesystem cache layout, and cache invalidation.

## Risks
- Real filesystem and timestamp manipulation make tests more environment-sensitive than pure `MockFS` tests.
- Many assertions depend on module cache path layout, `.pcm` existence, and published-cache naming.
- Duplicate module name resolution depends on compile-command `-fmodule-file`, `-fmodule-output`, and response-file expansion.
- The file is disabled on Windows, leaving platform-specific module escaping behavior to other coverage.

## Test/Build Signals
Passing tests signal that clangd can discover, build, cache, reuse, invalidate, and consume prerequisite module BMIs across realistic project layouts and feature requests. Failures often indicate module scanner, compile-command, filesystem cache, or AST-reader integration regressions.
