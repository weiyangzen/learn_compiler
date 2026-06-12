# Research: sources/llvm-project/clang-tools-extra/modularize/Modularize.h

## Purpose
This header contains common declarations shared by the modularize CLI and module-map assistant implementation.

## Important APIs/data structures
It declares global `Argv0` and `CommandLine`, dependency aliases `DependentsVector` and `DependencyMap`, and the top-level `createModuleMap()` function. `DependencyMap` maps a header path to headers that must be force-included before it.

## Control flow
The header itself has no runtime control flow. `Modularize.cpp` defines the globals and calls `createModuleMap()` in assistant mode after `ModularizeUtilities` loads header files, problem files, and dependencies.

## Dependencies
It depends on LLVM containers and string utilities (`ArrayRef`, `SmallString`, `SmallVector`, `StringMap`, `StringRef`) plus standard strings/vectors.

## Integration points
`ModuleAssistant.cpp` implements `createModuleMap()`. `ModularizeUtilities` populates `HeaderFileNames`, `ProblemFileNames`, and `DependencyMap` values consumed by that function. The globals are used for error messages and generated module-map comments.

## Risks
The globals are process-wide and assume single-tool invocation semantics. `createModuleMap()` receives references/views to caller-owned collections, so callers must keep them alive through generation. The dependency model is simple and treats any dependency as a reason to omit a header from generated modules.

## Test/build signals
Successful compilation confirms consistency between the shared declaration and `ModuleAssistant.cpp`/`Modularize.cpp`. Assistant-mode runtime success is the direct signal for `createModuleMap()`.
