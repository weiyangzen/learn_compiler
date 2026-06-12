# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/ReadabilityTidyModule.cpp

## Purpose
Registers the clang-tidy readability module and all readability check factories, including every check in this work item.

## Important APIs/Data Structures
Defines local `ReadabilityModule : ClangTidyModule` and overrides `addCheckFactories`. Uses `ClangTidyCheckFactories::registerCheck<T>` for each check name. A static `ClangTidyModuleRegistry::Add<ReadabilityModule>` performs module registration, and `ReadabilityModuleAnchorSource` forces object linkage.

## Control Flow
At static initialization, the registry entry named `readability-module` is created. When clang-tidy loads the module, `addCheckFactories` populates the factory map from user-facing check names to C++ check classes.

## Dependencies
Includes the clang-tidy module headers and all readability check headers. It depends on the module registry infrastructure in clang-tidy.

## Integration Points
This file is the central integration point for check discoverability. Missing a header or `registerCheck` entry makes a check unavailable even if implemented.

## Risks
Registration names are user-visible and must remain stable. Include order or missing headers can break builds. Adding duplicate names would collide in factory registration.

## Test/Build Signals
Build validates all included check declarations. clang-tidy module tests or `-checks=readability-*` discovery should confirm every intended check name is available.
