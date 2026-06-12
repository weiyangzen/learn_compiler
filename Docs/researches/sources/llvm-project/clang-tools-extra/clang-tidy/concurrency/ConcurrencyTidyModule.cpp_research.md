# Research: sources/llvm-project/clang-tools-extra/clang-tidy/concurrency/ConcurrencyTidyModule.cpp

## Purpose
Defines the clang-tidy module that registers concurrency checks.

## Important APIs/data structures
Contains `concurrency::ConcurrencyModule`, `addCheckFactories()`, `ClangTidyModuleRegistry::Add`, and `ConcurrencyModuleAnchorSource`.

## Control flow
Static registration creates `concurrency-module`; factory registration adds `concurrency-mt-unsafe` and `concurrency-thread-canceltype-asynchronous`.

## Dependencies
Includes clang-tidy module infrastructure plus `MtUnsafeCheck.h` and `ThreadCanceltypeAsynchronousCheck.h`.

## Integration points
Connects the two listed concurrency checks to clang-tidy's check factory mechanism and to the CMake library.

## Risks
Check names are user-facing and should remain stable; missing anchor linkage would prevent static registration.

## Test/build signals
Tests should verify both check names are discoverable when the module is linked.

## Additional scope note
Because this file has no per-check options, its research importance is registration coverage: both check classes must be included, named, linked, and anchored for runtime discovery.
