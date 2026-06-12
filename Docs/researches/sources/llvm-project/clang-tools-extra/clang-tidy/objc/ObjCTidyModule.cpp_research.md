# Research: sources/llvm-project/clang-tools-extra/clang-tidy/objc/ObjCTidyModule.cpp

## Purpose
Registers all Objective-C clang-tidy checks in this directory.

## Important APIs/Data Structures
Uses `ClangTidyModule`, `ClangTidyCheckFactories`, `registerCheck`, `ClangTidyModuleRegistry::Add`, and `ObjCModuleAnchorSource`.

## Control Flow
`addCheckFactories` registers each ObjC check with its public check name; static registry initialization exposes the module.

## Dependencies
Depends on core clang-tidy module headers and all local ObjC check headers.

## Integration Points
Integration point is clang-tidy module discovery and check-name mapping.

## Risks
Registration drift between docs, tests, and check names is the main risk.

## Test/Build Signals
Build/test signals include CMake compiling this source and clang-tidy listing all registered ObjC checks.
