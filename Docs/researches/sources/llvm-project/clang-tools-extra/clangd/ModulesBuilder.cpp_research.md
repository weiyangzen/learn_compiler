# Research: sources/llvm-project/clang-tools-extra/clangd/ModulesBuilder.cpp

## Purpose
This file implements clangd's C++20 prerequisite module builder. It discovers imported modules, resolves module names to source files, reuses or builds BMI/PCM files, publishes them to a persistent cache, validates freshness, and returns `PrerequisiteModules` suitable for parsing the requesting file.

## Important APIs/Data Structures
Key internal types are `FailedPrerequisiteModules`, `ReusablePrerequisiteModules`, `ModuleFile`, `PrebuiltModuleFile`, `BuiltModuleFile`, `CopyOnReadModuleFile`, `ModuleFileCache`, `ModuleNameToSourceCache`, `CachingProjectModules`, and `ModulesBuilderImpl`. Cache paths are derived from normalized source hashes and compile-command hashes. `ScopedModuleSourceLock` serializes publication per module-unit source. Validation uses `IsModuleFileUpToDate()` and `ASTReader` with content validation enabled.

## Control Flow
`buildPrerequisiteModulesFor()` obtains `ProjectModules`, wraps it in `CachingProjectModules`, gets direct required module names, and calls `getOrBuildModuleFile()` for each. That function resolves the module source, tries valid prebuilt module files from the compile command, computes the full transitive dependency order, and for each missing module obtains a compile command, runs project-root GC once, locks the source cache, checks in-memory and persistent cache entries, removes stale published files, builds new BMIs with `GenerateReducedModuleInterfaceAction`, copies the published BMI to a versioned read file, records it in caches, and appends it to `ReusablePrerequisiteModules`. Errors log and return `FailedPrerequisiteModules`.

## Dependencies
The implementation depends on `GlobalCompilationDatabase`, `ProjectModules`, clangd compiler setup utilities, source hashing/path support, LLVM filesystem/locking/process APIs, Clang frontend actions, serialization `ASTReader`, module cache APIs, and `ThreadsafeFS`. It also depends on compile-command stability because command hashes separate cache variants.

## Integration Points
`Preamble.cpp` invokes the builder through `ParseInputs::ModulesManager` and stores the result in `PreambleData::RequiredModules`; `ParsedAST.cpp` applies the recorded module files to future AST builds. `ProjectModules` provides required module names and source mappings, while Clang receives the final paths through `HeaderSearchOptions::PrebuiltModuleFiles`.

## Risks
The module path/source mapping can fail for third-party modules or stale compilation databases, producing a failed prerequisite result. Persistent cache correctness relies on source hashing, compile-command hashing, file-content validation, and lock discipline. The copy-on-read model avoids replacing files active readers use, but creates versioned files requiring destructor cleanup and GC. `getAllRequiredModules()` assumes acyclic dependencies and depends on module source lookup succeeding. GC removes `.pcm` files by access time under cache roots; incorrect timestamps or shared cache assumptions can affect reuse.

## Test/Build Signals
Tests should cover no-module files, direct and transitive imports, duplicate module names, stale persistent BMIs, command-hash separation, concurrent builders publishing the same BMI, prebuilt module reuse, failed source resolution, and copy-on-read cleanup. Build signals include Clang module API changes, `ASTReader` validation behavior changes, lock-file API changes, and `ProjectModules` result semantics.
