# Research: sources/llvm-project/clang-tools-extra/modularize/ModuleAssistant.cpp

## Purpose
This file implements modularize assistant mode: generating a starter `module.modulemap` from a list of headers, optional problem headers, dependencies, a header prefix, and an optional root module name.

## Important APIs/data structures
The anonymous `Module` class represents a generated module-tree node with `Name`, `HeaderFileNames`, `SubModules`, and `IsProblem`. Helpers include `ensureNoCollisionWithReservedName()`, `ensureVaidModuleName()`, `addModuleDescription()`, `loadModuleDescriptions()`, and `writeModuleMap()`. The exported API is `createModuleMap()` from `Modularize.h`.

## Control flow
`createModuleMap()` builds a root `Module` tree with `loadModuleDescriptions()` and writes it with `writeModuleMap()`. Each header is checked against the problem-file list, stripped relative to the native header prefix where possible, rejected from generation if it has dependencies, split into path components, sanitized into legal module names, inserted as nested submodules, and recorded as a header. `Module::output()` recursively writes module blocks, excludes problem or `.inl` headers, emits normal `header` entries otherwise, and adds `export *` when a module contains headers.

## Dependencies
The file depends on `Modularize.h`, LLVM `SmallString`, filesystem/path helpers, `ToolOutputFile`, and standard vectors. It also uses the global `Argv0` and `CommandLine` declared in `Modularize.h`.

## Integration points
`Modularize.cpp` calls `createModuleMap()` when `-module-map-path` is supplied. Header/problem/dependency collections are typically produced by `ModularizeUtilities` before assistant mode is entered.

## Risks
The module-name sanitizer contains a misspelled helper name but performs real behavior: replacing `-` and `.` and prefixing names that start with digits. It indexes `SafeName[0]`, so an empty path component would be unsafe if not filtered earlier. Headers with dependencies are omitted after a warning, which may surprise users expecting all input headers in the generated file.

## Test/build signals
Assistant-mode success produces a text module map with generated comments, nested modules, `header` or `exclude header` entries, and `export *` directives. File-open failures or tree-construction failures return false to the CLI.
