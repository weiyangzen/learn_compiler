# Research: sources/llvm-project/clang-tools-extra/clangd/ModulesBuilder.h

## Purpose
This header declares clangd's experimental C++20 modules builder. It provides a facade for discovering and building prerequisite module files needed to parse a source file.

## Important APIs/Data Structures
`PrerequisiteModules` is an abstract result object with `adjustHeaderSearchOptions()` to inject module files into a compiler invocation and `canReuse()` to validate that recorded module files remain fresh. `ModulesBuilder` is non-copyable/non-movable, constructed from `GlobalCompilationDatabase`, and exposes `buildPrerequisiteModulesFor(PathRef, const ThreadsafeFS&)` plus `hasRequiredModules(PathRef)`.

## Control Flow
Callers ask `ModulesBuilder` whether a file imports modules and then request a `PrerequisiteModules` object. Successful results can be applied to `HeaderSearchOptions` before parsing. Before reusing a previous result, callers are expected to call `canReuse()` against the current invocation and VFS.

## Dependencies
The public API depends on clangd compilation database, project-module discovery, path/threadsafe filesystem support, and Clang `CompilerInvocation`/`HeaderSearchOptions`. The implementation is hidden behind `ModulesBuilderImpl`.

## Integration Points
`Preamble` and AST-building paths use this through `ParseInputs::ModulesManager` to build prerequisite BMIs before parsing. `ProjectModules` supplies dependency/source mapping, while `HeaderSearchOptions::PrebuiltModuleFiles` is the handoff to Clang.

## Risks
The header documents deliberate limitations: module files are not broadly reused across source versions/files yet, making correctness simpler but space/time cost higher. Consumers must respect `canReuse()` or stale BMIs can be handed to Clang. Failure is represented by a `PrerequisiteModules` object in the implementation, so callers need to treat `canReuse()==false` as rebuild-required.

## Test/Build Signals
Tests should exercise empty module sets, reuse validation, required-module detection, and header-search adjustment. Build signals include Clang module option API changes and `ProjectModules` contract changes.
