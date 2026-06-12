# Research: sources/llvm-project/clang-tools-extra/clangd/ProjectModules.h

## Purpose
This header declares the project-module discovery interface used by clangd's C++20 modules support. It abstracts how clangd finds required modules, maps module names to source files, and reasons about duplicate module names in a project.

## Important APIs/Data Structures
`ProjectModules` defines `ModuleNameState` (`Unknown`, `Unique`, `Multiple`), `CommandMangler`, `getRequiredModules(PathRef)`, `getModuleNameForSource(PathRef)`, `getSourceForModuleName(StringRef, PathRef)`, `getModuleNameState(StringRef)`, and `setCommandMangler()`. `getProjectModules(shared_ptr<const CompilationDatabase>, const ThreadsafeFS&)` creates the implementation facade.

## Control Flow
Clients obtain a `ProjectModules` instance from the compilation database layer or factory, optionally install a command mangler, then query per-file module imports and module-source mappings. The `RequiredSrcFile` context lets implementations distinguish cases where the same module name maps to different sources in different programs.

## Dependencies
The header depends on clangd path/threadsafe filesystem/function support and Clang tooling compilation database types. The implementation decides whether to scan source, inspect compile commands, or combine both.

## Integration Points
`ModulesBuilder` relies on this interface to build transitive prerequisite BMIs. `GlobalCompilationDatabase::getProjectModules()` is the documented source for instances. Command mangling allows callers to apply the same compile-command adjustments used elsewhere in clangd before module discovery.

## Risks
The interface acknowledges that multiple files can declare the same module name across separate programs in one project. Implementations may return `Unknown` for state when global scanning is too expensive, so clients must be conservative. Empty strings/vectors represent missing information and may cause module-building failure upstream.

## Test/Build Signals
Tests should cover direct required-module queries, module-name extraction, contextual source lookup, duplicate module names, command mangling propagation, and empty-result behavior. Build signals include compilation database API changes and `ModulesBuilder` expectation changes.
